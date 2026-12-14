=== Welcart e-Commerce ===
Contributors: uscnanbu, welcart
Tags: Welcart, e-Commerce, shopping, cart, store
Requires at least: 5.6
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.11.38
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Welcart is a free WordPress e-commerce plugin with the top market share in Japan.

== Description ==

Welcart is a free WordPress e-commerce plugin with the top market share in Japan. It offers extensive features and flexibility to help you build your own online store with ease. Compatible with PHP 7.4 to 8.3.

= SHOPPING CART SYSTEM =

Sell physical products with no limits on the number of items or categories. Manage inventory with SKU codes and configure flexible pricing and shipping options. Additional extension plugins are available to support digital content sales and subscriptions. Over 16 payment services can be added through the official Welcart website.

[Welcart Payment services (Japanese)](https://www.welcart.com/wc-settlement/)

= DESIGN =

A free responsive theme (Welcart Basic) is available, along with premium themes. You can customize the design and layout however you like.

[Welcart Theme downloads (Japanese)](https://www.welcart.com/archives/category/item/itemgenre/template/)

= MANAGING SYSTEM =

Order data is automatically saved and updated in the database. The order list page offers powerful filtering by customer information, date, product type, and more. From the order editing page, you can modify order details, send confirmation emails, download receipt PDFs, and more.

= MEMBERSHIP SYSTEM =

Welcart includes a built-in membership system with no additional plugins required. The member list page supports searching by customer information and purchase history. A point system is also available for members.

== Installation ==

= AUTOMATIC INSTALLATION =

In your WordPress admin panel, go to Plugins > Add New, search for "Welcart", and click "Install Now".

= MANUAL INSTALLATION =

Download the plugin ZIP file. Then go to Plugins > Add New > Upload Plugin in your WordPress admin panel, and upload the ZIP file to install.

= ATTENTION =

During activation, Welcart writes data to tables such as postmeta, options, and terms. If you are installing on an existing site, backing up your data beforehand is strongly recommended. Welcart is not liable for any damages resulting from the use of this plugin. All operations are performed at the user's own risk.

= RECOMMENDED ENVIRONMENT =

- WordPress 5.6 or greater
- PHP 7.4 or greater
- MySQL 5.5 or greater
- Own domain with SSL (shared SSL is not recommended)

[Server Requirements (Japanese)](https://www.welcart.com/wc-condition/)

== Frequently Asked Questions ==

Please see [Welcart Forum (Japanese)](https://www.welcart.com/community/forums).

== Screenshots ==

1. Item List page on the admin screen
2. Editing orders page on the admin screen
3. Top page (Free official theme 'Welcart Basic')

== Changelog ==

14 Dec 2026
= V2.11.38 =
-----------
* This is a security release for the V2.11 series. V2.12.10 already contains these fixes, so there is no need to update if you are running V2.12.10.
* Security enhancement. reCAPTCHA v3 now rejects submissions with a missing or invalid verification token.
* Security enhancement. Fixed the bug that the inquiry was accepted even when sent from outside the inquiry form.
* Security enhancement. The password entered when registering as a member at checkout is no longer saved in the order data or the log.
* Security - Point discounts can no longer be applied to orders from guests who are not logged in, or on sites where the point feature is disabled. Thanks to derioii for the report.
* Security - Amounts such as discounts and shipping charges are now recalculated when an order is placed, so amounts sent from the browser are no longer saved in the order.
* Security - Fixed vulnerabilities in payment processing. Thanks to Priyanshu Kumar Thakur and Adik Velix for the report.
* Changed - For credit card payments with Remise, Payment for and ROBOT PAYMENT, an order is now registered as "Pending" until the payment notification from the payment service provider is confirmed, and the status is released when the notification arrives.
* Fixed - Fixed an issue where, on sites using reCAPTCHA v3, member registration or checkout could fail when the form was submitted after the page had been left open for a while.

For older versions, please see the [Changelog Archive (Japanese)](https://www.welcart.com/about/changelog/).
