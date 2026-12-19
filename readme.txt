=== Tabvera - Product Tabs for WooCommerce ===
Contributors: motylanogha
Tags: product tabs, woocommerce product tabs, woocommerce custom tabs, woocommerce tabs, custom tabs
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 1.2.6
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add reusable custom tabs with your own content to every WooCommerce product page, alongside the native tabs, with safe HTML.

== Description ==

Tabvera lets you add your own reusable tabs to the WooCommerce single product page, alongside the native Description, Additional information and Reviews tabs.

Define your tabs once under **WooCommerce > Tabvera Tabs** and they show up on every product. It suits content you'd otherwise paste into each product by hand: shipping and returns, size guides, care instructions, warranty notes.

Each tab is a title plus a content box that accepts the same limited HTML WordPress allows in posts (links, lists, bold, headings) via `wp_kses_post`. Each tab has a position among the native WooCommerce tabs (first, after the description, before the reviews, or after the reviews, the default), and you can toggle each one on or off without deleting it.

The code lives at [github.com/wppoland/tabvera](https://github.com/wppoland/tabvera) if you want to read it, report a bug or suggest a tab feature.

= Documentation and links =

* **Documentation**: [plogins.com/tabvera/docs/](https://plogins.com/tabvera/docs/)
* **Plugin page**: [plogins.com/tabvera/](https://plogins.com/tabvera/)
* **Source code**: [github.com/wppoland/tabvera](https://github.com/wppoland/tabvera)
* **Bug reports and feature requests**: [github.com/wppoland/tabvera/issues](https://github.com/wppoland/tabvera/issues)
* **Tabvera Pro**: [plogins.com/tabvera-pro/](https://plogins.com/tabvera-pro/)


= What it does =

* Adds your reusable tabs to every single product page, after Description, Additional information and Reviews.
* Stores tab content as `wp_kses_post`-sanitised HTML on save, and by default sanitises it again on output.
* Optional **Shortcodes and blocks in tabs** setting (off by default) runs tab content through the standard WordPress content filters instead, so shortcodes and blocks render.
* Hooks the standard `woocommerce_product_tabs` filter at a late priority, so native and third-party tabs keep their place.
* Admin screen follows core WordPress styling.
* A disabled tab, or one with no content, simply isn't rendered.

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Tabvera Pro ==

Tabvera Pro is a separate paid plugin that extends Tabvera.

Included in Tabvera:

* Global tabs
* Per-tab toggle
* Master switch
* Safe HTML
* Position per tab

Tabvera Pro adds:

* Category rules
* Tab ordering
* Tab icons
* Conditional display
* Per-product tabs

The free edition is not a trial and its features stay available without a time limit.

* **Tabvera Pro** - [plogins.com/tabvera-pro/](https://plogins.com/tabvera-pro/)
* **Compare editions and pricing** - [plogins.com/tabvera-pro/pricing/](https://plogins.com/tabvera-pro/pricing/)
* **PRO documentation** - [plogins.com/tabvera-pro/docs/](https://plogins.com/tabvera-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/tabvera`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be active.
3. Go to **WooCommerce > Tabvera Tabs** to add your tabs.

== Frequently Asked Questions ==

= Does it require WooCommerce? =

Yes. Tabvera requires an active WooCommerce installation.

= What HTML is allowed in tab content? =

The same safe subset WordPress allows in post content (`wp_kses_post`): links, lists, headings, bold/italic, images, blockquotes and similar. Scripts and unsafe markup are stripped on save, and again on render unless **Shortcodes and blocks in tabs** is on.

= Where do the custom tabs appear? =

On the single product page tab list, at the position set on each tab: first, after Description, before Reviews, or after Reviews (the default). Tabs with the same position keep the order of the settings screen.

= Can I reuse the same tab on many products? =

Yes. Tabs are created once under WooCommerce > Tabvera Tabs and every enabled tab shows on every product, so one tab is reused across the whole catalogue by design. Choosing which products a tab appears on is not part of the free plugin.

= Is tab HTML safe? =

Yes. Content is sanitised with `wp_kses_post` on save, and with the default settings again on output; scripts are stripped. With **Shortcodes and blocks in tabs** on, the output pass is the standard WordPress content filters instead of `wp_kses_post`, so whatever a shortcode or block returns is printed as that shortcode or block produced it.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. The Tabvera settings screen for managing reusable tabs.
2. Custom tabs rendered on the single product page.

== External Services ==

Tabvera does not connect to any external services. It makes no remote API calls, loads no fonts, scripts or styles from a third party, and sends no data off your site. Your tab definitions are stored locally in a single WordPress option (`tabby_settings`), with a version marker in `tabby_db_version`, and both are removed on uninstall. The admin and front-end CSS and JavaScript it loads are bundled with the plugin and served from your own site.

== Translations ==

Tabvera is fully translatable and ships the `tabvera.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Tabvera stores only its tab settings in your WordPress database; it collects no visitor data, sets no cookies and sends nothing off-site.

Full details: [plogins.com/tabvera/privacy/](https://plogins.com/tabvera/privacy/)

== Changelog ==

= 1.2.6 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.2.5 =
* PRO notice on the settings screen: plainer wording and plain quotes in the feature cards.

= 1.2.4 =
* Readme: the FAQ names the settings screen as the menu shows it (WooCommerce > Tabvera Tabs). No code change.

= 1.2.3 =
* Admin stylesheet header no longer mentions a dark mode the settings screen does not have.

= 1.2.2 =
* Plugins list shows a shortcut to the settings screen.

= 1.2.1 =
* Readme and settings screen: PRO features documented.

= 1.2.0 =
* New: a Position setting per tab: first, after the description, before the reviews, or after the reviews. Existing tabs stay after the reviews.
* Changed: renaming a tab keeps its internal id, so add-on data stored for the tab (category rules, per-product content) stays with it.
* Fixed: a tab holding only an image, video or audio no longer opens onto an empty panel.

= 1.1.8 =
* Fixed: deleting the plugin on a multisite network now removes its settings from every site, not only the main one.

= 1.1.7 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.1.6 =
* The Upgrade to PRO links open the pricing page in the admin's language where plogins.com has one, and tell plogins.com which plugin the visit came from (utm_source, utm_medium and utm_campaign in the link). Nothing is sent from your site.
* Readme: the PRO section lists what the free plugin includes and what the paid edition adds as two lists, which WordPress.org can display (it does not display tables).

= 1.1.5 =
* Readme only: a PRO section with links to the paid edition.

= 1.1.4 =
* Fixed: the ochre edge on Tabvera's tab panels no longer covers the first letter of the title and text on themes that load the default WooCommerce stylesheet.
* Fixed: saving the Tabvera settings now shows the "Settings saved" confirmation, and any save error.
* The upgrade card no longer lists shortcodes and blocks in tabs, which the free plugin already does.
* The readme now describes the Shortcodes and blocks in tabs setting and what it changes about output sanitising.

= 1.1.3 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.2 =
* Renamed to Tabvera, a plain English name in place of the Esperanto one. The text domain and the plugin folder follow the name; the stored settings, options and every hook are unchanged.
* Applying the core the_content filter to rich tab content is now marked as deliberate, so Plugin Check reports no warnings.

= 1.1.1 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.1.0 =
* Renamed to Langeto. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Langeto is Esperanto for a tab. The text domain follows the name; the stored data, the settings and every hook are unchanged.

= 1.0.15 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.14 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.13 =
* Changed: **Shortcodes and blocks in tabs** now shows what it reaches. It is a single switch that changes how every tab body below is rendered, which was invisible from inside a tab, so each tab content box now carries a badge while the switch is on. The badge is rendered from the saved settings, so it is correct with JavaScript switched off, and it follows a tab you add before saving.

= 1.0.12 =
* New: **Shortcodes and blocks in tabs**, a setting on the Tabby screen. The plugin could always run a tab body through the normal WordPress content filters, but that path was held shut by a hardcoded value only the paid add-on ever flipped, which makes it a built-in feature the plugin refused to run. It is a setting now, off by default because it is a wider surface than the safe-HTML pass used otherwise.

= 1.0.11 =
* The translation template was regenerated. It still named an older version of the plugin and pointed at source lines that had since moved, which is what translation tools read to show a string in context.

= 1.0.10 =
* Renamed to Plogins Tabby - Product Tabs for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.9 =
* Removed the "Tested up to" header from the main PHP file. It belongs in readme.txt only, where it is already declared; present in both, the header can override the readme and show a compatibility version that was never intended.

= 1.0.8 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.7 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.6 =
* A tab with an empty content box no longer shows on the product page, so shoppers never open a tab that holds nothing but its heading.
* The settings screen now says that such a tab is kept for later but stays off the storefront.

= 1.0.4 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.3 =
* Fixed low-contrast admin headings under an OS dark-mode preference.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.1.2 =
* Renamed to Plogins Tabby for WooCommerce for a more distinctive plugin name.

= 0.1.1 =
* `tabby/use_rich_tab_content` and `tabby/tab_panel_html` filters so premium add-ons can run shortcodes and blocks in tab bodies.

= 0.1.0 =
* Initial release: reusable custom product tabs with safe HTML content, managed from a WooCommerce-submenu settings screen.
