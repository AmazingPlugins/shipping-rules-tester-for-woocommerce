=== AP Shipping Rules Tester for WooCommerce ===
Contributors: amazingplugins
Tags: woocommerce, shipping, shipping zones, shipping rates, troubleshooting
Requires at least: 6.6
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.2.10
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Find which WooCommerce shipping zone a package matches and why a rate is missing, without changing your shipping settings.

== Description ==

A shipping rate is missing, or the wrong zone matches. Shipping Rules Tester shows which WooCommerce shipping zone and local methods match a sample destination and package, without changing your shipping settings.

Enter a destination and run a quick package check, or open the advanced builder for multiple items, shipping classes, dimensions, and saved products. The plugin runs a read-only test and shows the matched zone, calculated local rates, and methods that did not return a rate.

Methods that need live cart data or an external provider are listed as skipped. Test inputs and results are not saved. Installed extensions can affect WooCommerce calculations through their hooks, so confirm results at checkout.

== Common problems it helps find ==

* **The wrong zone matches.** The result names the matched zone and shows its location rules. Change the postcode or state and run the test again to see where one zone ends and the next begins.
* **A method returns no rate.** Disabled, no-rate, and skipped methods each come with an explanation, so you can tell a configuration problem from a method the test cannot calculate.
* **Free shipping does not appear.** Try package values just below and above your threshold. Rules that need a coupon or live cart data are marked as skipped.
* **A product gets a different rate.** Pick a saved product to use its shipping class, weight, dimensions, and tax class, then compare it with another package.

The tester checks local rules only. It does not include coupons, customer roles, subscriptions, live-cart state, or carrier rates. Confirm the result at checkout.

== Do you need this plugin? ==

Maybe not. WooCommerce has a built-in debug mode: go to WooCommerce > Settings > Shipping > Shipping settings, select Enable debug mode, and load the classic Cart page with a shippable product and your test address. WooCommerce shows a notice naming the matched zone. Its documentation says not to rely on that notice in the Cart or Checkout blocks, and to turn debug mode off afterwards because customers can see it.

This plugin is for when you want to compare several destinations or packages without building a cart each time, or when the notice does not appear. The guide at https://amazingplugins.com/blog/how-to-test-woocommerce-shipping-zones-and-rates/ walks through both.

== Features ==

* Match a sample destination to a WooCommerce shipping zone.
* Test built-in flat rate, free shipping, and local pickup methods.
* Use package value, weight, and quantity in the test.
* Pick a product from a popover with up to ten suggestions. Search runs automatically after three characters.
* Search countries by name, two-letter code, or three-letter code.
* Test its shipping class, dimensions, weight, net price, and tax class.
* Build a multi-item package with synthetic items and per-item quantities.
* Use quick scenarios for standard orders, free-shipping checks, heavy parcels, and local pickup.
* Clearly identify methods that need live cart data or an external provider.
* Show disabled, no-rate, and skipped-method explanations.
* Show the location rules for the matched shipping zone.
* Compare multiple test scenarios in the browser without saving them.
* Use WooCommerce's shipping APIs without changing shipping settings, products, orders, or customers.
* Keep the tool local to the WooCommerce admin screen.

== Installation ==

1. Install and activate WooCommerce.
2. Upload the `ap-shipping-rules-tester-for-woocommerce` folder to `/wp-content/plugins/`, or install the ZIP from the Plugins screen.
3. Activate the plugin.
4. Go to **WooCommerce > Shipping Rules Tester**.
5. Enter a sample destination and package, then choose **Test shipping rules**.

== Frequently Asked Questions ==

= Why is my shipping rate missing at checkout? =

Start with the matched zone. WooCommerce uses the first zone that matches, so a broad zone above a specific one can take over. Then check that the zone has an enabled method, the method's own conditions, and the product's shipping class. Run the destination and package through the tester to see which zone and methods match. If the rate depends on a coupon, a customer role, or a carrier, test it at checkout.

= How do I see which shipping zone matched? =

Enter the destination and package on WooCommerce > Shipping Rules Tester and choose **Test shipping rules**. The result names the matched zone. WooCommerce's own debug mode can also show the zone on the classic Cart page.

= Does this change my shipping settings? =

No. The plugin reads the current configuration and calculates a sample result. It does not save changes.

= Can I compare destinations or packages? =

Yes. Run one test, choose **Keep result and test another**, change the inputs, and run the next test. The comparison stays in the current browser tab and is cleared when you leave the page or choose **Clear comparison**.

= Which units does the tester use? =

Package value uses the store currency and excludes product tax. Weight uses the configured WooCommerce unit. Quick fields describe the complete package. The first advanced row preserves those totals; additional rows use per-item values. Each row is labelled accordingly.

= Are external shipping providers contacted? =

The plugin skips external-provider shipping methods and makes no direct external requests. WooCommerce still runs hooks from installed extensions. Those extensions can have their own network activity.

= How are taxes calculated? =

Shipping taxes use the sample destination and package tax classes, or the shop base when configured. Local pickup uses base tax unless that WooCommerce behavior is disabled. Saved tax-inclusive product prices are converted to net package values.

Billing-address tax is marked as untested because this form only collects a shipping address. Tax-inclusive shipping extensions are skipped. Customer exemptions and checkout-specific extension behavior need a real checkout test.

= Does this test real cart contents? =

No. The test uses synthetic items or saved products and builds an unsaved package for the shipping method. It doesn't include coupons, customer roles, subscriptions, or live-cart state. Methods that require that context may need a real checkout test.

= What happens when I select a product? =

The tester reads the saved product's current price, weight, dimensions, shipping class, and tax class. It doesn't save changes. Its net price and weight replace manual fields for that item. Totals appear after you run the test.

Hover over, focus, or tap the product field to see up to ten suggestions. Type at least three characters to search by name, SKU, or ID. Real products appear first, with Synthetic package last. Synthetic stays selected until you choose a product. Each advanced row has its own picker.

= Which country names and codes are shown? =

The picker uses full English ISO 3166-1 names, such as United States of America (US/USA). United Arab Emirates displays AE/ARE/UAE, combining its ISO codes with the familiar abbreviation. All three work in search. Search also accepts the full name or the localized WooCommerce country name. The submitted destination still uses WooCommerce's two-letter code. Countries without an official three-letter code keep their WooCommerce name and code.

The bundled country data contains names and code pairs from the league/iso3166 dataset. No country lookup service is contacted.

= Does this work with HPOS? =

Yes. The tester does not read or change order data and does not depend on the order storage mode.

== Screenshots ==

1. Scenario builder and advanced package options.
2. Matched zone, package summary, and shipping method results.

== Changelog ==

= 1.2.10 =
* Readme only: clearer description of the problems the tester helps find, a note on WooCommerce's built-in debug mode, and a troubleshooting tag. No code changes.

= 1.2.9 =
* Tested with WordPress 7.2.

= 1.2.8 =
* Admin screen colors now match amazingplugins.com.

= 1.2.7 =
* Internal names now use a unique prefix so they do not collide with other plugins.

= 1.2.6 =
* Restored standard WordPress sizing and spacing for admin notices.

= 1.2.5 =
* Removed the explanatory notice about other plugins' admin messages.

= 1.2.4 =
* Matched translations and the release folder to the assigned WordPress.org slug.
* Corrected the plugin page URL and removed directory screenshots from the installable ZIP.

= 1.2.3 =
* Restyled result actions with icons, keyboard focus states, and mobile-friendly buttons.
* Added a smooth editor reveal that respects reduced-motion preferences.
* Moved kept-result feedback above the editor.
* Fixed alphabetical country ordering and the Kosovo flag.
* Added AE/ARE/UAE labels and search aliases for United Arab Emirates.

= 1.2.2 =
* Replaced catalog search buttons with product-picker popovers in quick and advanced packages.
* Added ten initial suggestions and automatic search after three characters.
* Kept synthetic packages available as the last picker option.
* Added full ISO country names and searchable two-letter/three-letter code pairs without duplicate codes.

= 1.2.1 =
* Fixed shipping tax calculations to use the sample destination and package tax classes.
* Converted saved tax-inclusive product prices to net values and marked unsupported tax contexts.
* Preserved advanced edits and exact package totals when switching modes.
* Fixed validation of inactive fields and clarified saved-product totals.
* Added catalog search for simple products and variations.
* Added calculation and browser regression coverage.

= 1.2.0 =
* Added a responsive scenario builder with quick presets and clearer results.
* Added advanced multi-item package tests with synthetic dimensions and shipping classes.
* Added richer loading, status, rate, and comparison views.

= 1.1.0 =
* Added read-only saved product context for local shipping tests.
* Added product-aware integration and browser coverage.

= 1.0.0 =
* Initial development release.
