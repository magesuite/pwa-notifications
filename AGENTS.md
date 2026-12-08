# MageSuite_PwaNotifications

## Overview

- Module: `MageSuite_PwaNotifications`
- Namespace: `MageSuite\PwaNotifications`
- Package: `creativestyle/magesuite-pwa-notifications`
- GitLab repo: `magesuite/pwa-notifications`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_Pwa`: service worker layout handle `pwa_serviceworker_index` (block `pwa.service-worker`), `ViewModel\Data`, config section `pwa`, success page block `pwa.a2hs.guide`
  - `MageSuite_Queue`: `Service\Publisher` and `Api\Queue\HandlerInterface` for asynchronous sending
  - `minishlink/web-push` ^10: VAPID keys and Web Push delivery
  - `Magento_Sales`, `Magento_Checkout`, `Magento_Customer`, `MageSuite_ThemeHelpers` (icons): used but not sequenced
  - theme-creativeshop: styles in `src/MageSuite_PwaNotifications/`
- Admin config: MageSuite tab, section `pwa` (from magesuite-pwa), groups `permission`, `management`
- ACL: `MageSuite_Pwa::config_pwa` (section of magesuite-pwa)
- Config reader: `Helper/Configuration.php`

## Summary

Adds Web Push notifications to the MageSuite PWA: browsers subscribe through anonymous REST endpoints, each subscription is stored as a device and linked to orders, emails and customer accounts, and devices hold named permissions (order status, advertisement, plus permissions added by other modules such as back-in-stock). Notifications are published to the MageSuite queue and sent with VAPID by a consumer; out of the box a "your order was shipped" push goes out on shipment save. It also renders the opt-in panel on the checkout success page, a notification settings page in the customer account and the push handlers of the service worker.

## Features

### 1. Device registration (subscriptions)

- Entry: REST `POST /V1/pwa/device_information` and `GET /V1/pwa/device_identifier` (`etc/webapi.xml`, `anonymous`) → `Model/DeviceInformationManagement.php`; frontend `web/js/cookie-check.js` (every page, `default.xml`, `ifconfig="pwa/general/is_enabled"`) and `web/js/notification-panel.js`
- DB: `pwa_device` (`endpoint`, `p256dh`, `auth`, `identifier` = sha256 of endpoint + keys); `Model/Device.php`, `Model/ResourceModel/Device.php`
- Logic:
  - JS resubscribes on every page when the browser permission is `granted` and posts when the cookie `pwa_device_endpoint` is missing or differs from the subscription endpoint; the response endpoint is stored in that cookie for 1 year
  - `save()` finds the device by endpoint (or `oldEndpoint`), falling back to the session device; creates it when missing, replaces endpoint and keys when `oldEndpoint` is given, then dispatches `pwa_device_saved` and stores the ID in the session (`pwa_device_id`)
  - `Observer/Device/RegisterDeviceIdentifierFromCookie.php` (`controller_action_predispatch`, global) loads the device from the cookie into the session on every controller request, deleting an unknown cookie
  - the service worker posts `pushsubscriptionchange` with old and new endpoint (`templates/push.phtml`)
- Gotchas:
  - REST calls do not dispatch `controller_action_predispatch`; the permission endpoints work only with a session device set by an earlier storefront page or `save()`
  - all endpoints are anonymous: whoever knows a device's endpoint can replace its keys
  - failed pushes (e.g. expired subscription, HTTP 410) are only logged; devices are never removed

### 2. Linking devices to orders, emails and customers

- Entry: plugin `Plugin/Magento/Sales/Model/OrderManagement/LinkDeviceWithPlacedOrder.php` `afterPlace` on `Magento\Sales\Model\Service\OrderService` (global `etc/di.xml`, no sortOrder); observer `Observer/LinkLastOrderWhenDeviceIsCreated.php` (`pwa_device_saved`, last real order from checkout session); observer `Observer/Customer/LinkCustomerWithDevice.php` (`customer_login`)
- DB: `pwa_order_device`, `pwa_email_device`, `pwa_customer_device`; writes through `Model/*ToDeviceRepository.php` with `insertOnDuplicate()`; `Model/Order/LinkOrderWithDevice.php` writes order, then email, then customer
- Logic:
  - `Model/Device/GetRelatedDevices.php` merges devices sharing an email, an order or a customer; permissions are read and written for the device and all related devices together
- Gotchas:
  - permissions are effectively shared across all devices of the same customer/email, so changing them on one device changes them on the others
  - `magesuite-back-in-stock-pwa-notifications` observes `pwa_device_saved` too and uses `Helper\Session`, `SendByDevice`, `PermissionManagement` and the notification panel template

### 3. Permissions

- Entry: `Model/Permission/Pool.php` (permissions from `etc/di.xml`: `order_status_notification`, `advertisement`; other modules add items), `Model/Permission/Repository.php`, REST `POST /V1/pwa/permission`, `DELETE /V1/pwa/permission/:permission`, `GET /V1/pwa/permission` → `Model/PermissionManagement.php`
- Config: `pwa/permission/order_status_notification` (default `1`), `pwa/permission/advertisement` (`1`); a permission without a config value counts as available
- DB: `pwa_permission` (unique `identifier`), `pwa_device_permission`
- Logic:
  - `Setup/Recurring.php` inserts the identifiers of the pool into `pwa_permission` on every `setup:upgrade`; `add`/`remove` ignore identifiers missing there
  - `add()` returns `false` when the session has no device; the account page shows "Push notifications are not enabled" then (IPET-1746)
- Gotchas:
  - `Recurring` filters the pool by config (default scope), so a permission disabled at the time of `setup:upgrade` is not inserted and cannot be granted until the next upgrade after enabling it
  - `Repository::getPermissionsIds()` caches the identifier map per instance

### 4. Sending notifications

- Entry: `Model/Notification/SendByDevice.php`, `SendByEmail.php`, `SendByCustomer.php`, `SendByOrder.php` (implement `Api/SendNotificationInterface.php`) → `Model/Notification/PublishToQueue.php` → consumer `Model/Notification/Queue/Consumer.php`
- Config: `pwa/notifications/server_public_key` / `server_private_key`, encrypted, generated by data patch `Setup/Patch/Data/GenerateServerKeys.php`; not in `system.xml`
- Logic:
  - senders return `sent`, `missing_device_id` or `insufficient_permissions`; required permissions must all be present on the union of the target devices
  - one queue message per device: the JSON of `Model/Data/Notification.php` (title, body, icon, image, badge, `data.url`, `deviceId`), published with the consumer class as handler
  - the consumer loads the device and sends with `Minishlink\WebPush\WebPush` (`Model/WebPush/Factory/Client.php`)
- Gotchas:
  - messages wait until the MageSuite queue consumer runs: `magesuite.consumer.db`, or `magesuite.consumer.amqp` with RabbitMQ (README)
  - the VAPID subject is hardcoded to `https://magesuite.me` for every shop
  - the public key is printed into every page (`cookie-check.phtml`) and the success page panel; regenerating the keys breaks existing subscriptions
  - `Notification::__toString()` sends `''` for unset title, icon and badge, while `push.phtml` falls back to the PWA name and theme icons only for `undefined`/`null`: such pushes show an empty title and no icon

### 5. Shipment notification

- Entry: `Observer/Order/Shipment/NotifyAboutOrderShipment.php` on `sales_order_shipment_save_after` (global `etc/events.xml`)
- Config: `pwa/permission/order_status_notification`
- Logic:
  - emulates the order's store, sends "Order status" / "Your order %1 was shipped" through `SendByOrder` with required permission `order_status_notification`
- Gotchas:
  - fires on every shipment save, not only on creation, so a re-saved shipment sends again
  - the config check runs before store emulation, i.e. in the scope of the saving area (admin: default)
  - `customization-magesuite` ships demo orders automatically after placing (`ShipOrderAfterOrderIsPlaced`)

### 6. Frontend: opt-in panel, account page, service worker

- Entry:
  - success page: `checkout_onepage_success.xml`, block `notification.panel.main` (`notification-panel.phtml`, after `pwa.a2hs.guide`) and `notification.panel.shipping` (`js-init.phtml` → `web/js/notification-panel.js`), both `ifconfig="pwa/permission/order_status_notification"`
  - account: link in `customer_account.xml` (`ifconfig="pwa/management/user_area_notification_link"`, default `1`), page `pwanotifications/notifications` (`Controller/Notifications/Index.php`, `ViewModel/Permissions.php`, `notifications-customer.phtml`, `web/js/manage-notifications.js`)
  - service worker: `pwa_serviceworker_index.xml` adds `push.phtml` (push display, notification click opens `data.url`, `pushsubscriptionchange`)
- Logic:
  - panel texts per state (request, pending, granted, alreadyGranted, autoReject, userReject) come from layout `js_config`; a decline is stored in `localStorage['magesuite-notification-declined-<type>']` and `showAgainTime` (JS default `0`) controls when the panel shows again (MGS-4108)
  - the panel listens to `bis:modalclosed` / `bis:formclosed` of back-in-stock
- Gotchas:
  - `Controller/Notifications/Index.php` calls `_redirect()` for guests but does not return it, and still returns the page

## Known inaccuracies

- `etc/db_schema.xml`: the foreign key inside `pwa_email_device` declares `table="pwa_order_device"`; `pwa_order_device.order_id` is `identity="true"` in a composite key; `pwa_customer_device` reuses the referenceId `PWA_ORDER_DEVICE_DEVICE_ID_TO_PWA_DEVICE_DEVICE_ID`; there is no `db_schema_whitelist.json`
- `Api/Data/PermissionInterface.php` is empty and unused
- the plugin class sits under `Plugin/.../OrderManagement/` but intercepts `OrderService`
- `etc/changelog.xml` is out of order (1.4.4 dated after 1.4.5, 1.5.4 before 1.5.3)
- `Recurring` implements `InstallSchemaInterface` and writes data with `insertOnDuplicate()`

## Tests

- Integration: send by order, email and customer publish to the queue; consumer sends, skips missing device, logs failures (Web Push client mocked); permission pool, repository, `DevicesHavePermissions`; order/customer/last-order linking
- Unit: `Test/Unit/Model/Data/NotificationTest.php` (JSON mapping)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-pwa-notifications/Test/Integration/` (run as in `mgs-cli`)
- Not covered: REST device registration, shipment observer, frontend JS, service worker handlers
