=== Welcart e-Commerce ===
Contributors: uscnanbu, welcart
Tags: Welcart, e-Commerce, shopping, cart, store
Requires at least: 5.6
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.12.7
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

= Where do I report security bugs found in this plugin? =
Please report security vulnerabilities found in the Welcart e-Commerce plugin to support@welcart.com. Please do not post them on the public forum.

Please see [Welcart Forum (Japanese)](https://www.welcart.com/community/forums).

== Screenshots ==

1. Item List page on the admin screen
2. Editing orders page on the admin screen
3. Top page (Free official theme 'Welcart Basic')

== Changelog ==

2 Nov 2026
= V2.12.7 =
-----------
* Security enhancement (XSS). [WelcartPay/e-SCOTT][ZEUS] The URL parameters on the payment error page are now escaped.
* Security enhancement. Forged payment notifications and browser returns no longer register an order.
* Security enhancement. [ZEUS][Epsilon][WelcartPay/e-SCOTT] The payment processing now stops when the nonce check fails.
* Security enhancement. [SBPS] The token payment amount is now taken from the order data, not the request.
* Security enhancement. [Payment For][AnotherLane][ZEUS] Added the client IP check to the remaining payment notifications.
* Security enhancement (XSS, Content Injection). The delivery date and time and the inquiry input in the HTML mail are now escaped, and shortcodes in it are no longer expanded. Thanks to xwashira - Patchstack for the report.
* Security enhancement (XSS). The payment status field on the order list is now escaped. Thanks to AndrewN - Patchstack for the report.
* Security enhancement (XSS). [ZEUS] The payment history on the order edit screen is now escaped.
* Security enhancement (XSS). [ZEUS] The last 4 card digits output to front-end JavaScript are now escaped.
* Security enhancement (XSS). The customer input on the confirmation and delivery pages is now escaped.
* Security enhancement (XSS). The URL path output to JavaScript on the new member list is now escaped.
* [ROBOT PAYMENT] Fixed the bug that no order was created when the kickback arrived before the browser return.
* Fixed the bug that a member without a house number was sent back to the cart page on bank transfer, etc.
* Fixed the bug that "Alternative Text" and "Caption" of the item image could not be updated.

For older versions, please see the [Changelog Archive (Japanese)](https://www.welcart.com/about/changelog/).
