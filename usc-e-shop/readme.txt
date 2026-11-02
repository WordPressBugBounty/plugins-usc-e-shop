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
* Security enhancement (XSS). [WelcartPay/e-SCOTT][ZEUS] The URL parameters displayed on the payment error page are now escaped.
* Security enhancement. An order is no longer registered when the result notification or the browser return from the payment gateway is forged.
* Security enhancement. [ZEUS][Epsilon][WelcartPay/e-SCOTT] The payment processing is now stopped when the nonce verification fails.
* Security enhancement. [SBPS] The payment amount of the token payment is now taken from the order data instead of the request parameters.
* Security enhancement. [Payment For][AnotherLane][ZEUS] Added the client IP check to the payment notifications that did not have it.
* Security enhancement (XSS). The desired delivery date and time in the HTML mail, and the sender's input in the HTML mail of the inquiry form are now escaped. Shortcodes in the sender's input are no longer expanded.
* Security enhancement (XSS). The payment status field on the order list is now escaped.
* Security enhancement (XSS). [ZEUS] The values from the payment notification in the payment history on the order edit screen are now escaped.
* Security enhancement (XSS). [ZEUS] The last 4 digits of the card number output to JavaScript on the front end are now escaped.
* Security enhancement (XSS). The values entered by the customer on the confirmation page and the delivery page are now escaped.
* Security enhancement (XSS). The URL path output to JavaScript on the new member list is now escaped.
* [ROBOT PAYMENT] Fixed the bug that the order was not created when the kickback arrived before the browser return.
* Fixed the bug that a member without the house number registered was returned to the cart page when completing an order with bank transfer, etc.
* Fixed the bug that "Alternative Text" and "Caption" of the item image could not be updated.

For older versions, please see the [Changelog Archive (Japanese)](https://www.welcart.com/about/changelog/).
