=== Auto Limit Posts Reloaded Safe ===

Contributors: noricksaeki
Tags: excerpt, read more, auto excerpts, classic editor, archive
Requires at least: 6.0
Tested up to: 6.7
Requires PHP: 8.0
Stable tag: 2.5.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Security-maintained fork of Auto Limit Posts Reloaded for modern WordPress and PHP versions.


== Description ==

Auto Limit Posts Reloaded Safe is a maintained and security-improved fork of the original Auto Limit Posts Reloaded plugin.

This fork improves compatibility with modern WordPress and PHP versions while preserving the original classic functionality.

The plugin allows you to format your references to the full text of your post. You can decide the specific reference text ("Read More," "Read Full Text," etc), use CSS directions from inside the admin section of your blog and / or in your main style sheet, in order to decorate or not this reference with a border, particular colors or letter spacing, etc. 

The default options proved satisfactory enough, so that most probably you will just activate the plugin and go without making any changes in the settings at all. However, the plugin is extremely easy to configure / fine tune according to your needs.

Auto Limit Posts will **not** include the *rel=nofollow* tag in reference links to the full text of your posts.  NoFollow may have a negative impact for the popularity of a page, and I don't see why a blog should give a NoFollow direction concerning its main addresses.

Auto Limit Posts cuts a post after an exact number of letters, or at the end of a word that is close to that number of letters, or at the end of the first paragraph. 

HTML tags you may have in your post (image tags, link tags, etc) can be stripped automatically to prevent breaking your page. Shortcodes too can be automatically removed. A sharing option is also available.

You can see live how the plugin works (in this case the "limit by word" option is used) at the web site of [Live Desktop Gadgets](https://windowslivegadgets.com/gallery/) where Auto Limit Posts is used to feature excerpts leading to screenshots and downloads in the full text of each post.

* Check also the [home page of Auto Limit Posts](https://www.thefreewindows.com/16305/download-auto-limit-posts-free-wordpress-plugin-create-automatic-excerpts/) for more information or support. 

Enjoy!


== Improvements in this fork ==

* PHP 8.2+ compatibility
* WordPress 6.7+ compatibility
* Nonce verification
* Sanitization and escaping improvements
* XSS mitigation
* target="_blank" security fixes
* Duplicate ID fixes
* PHP warning prevention
* Improved compatibility with modern themes


== Installation ==

Follow the usual way of installing WordPress plugins: unzip the archive and upload its folder inside the plugins folder of your blog, then activate and configure it. Or just paste the words Auto Limit Posts Reloaded in the search box of the WordPress "Add New" plugin section.

== Original Plugin ==

Original plugin by TheFreeWindows:
https://www.thefreewindows.com/

This fork is independently maintained and is not affiliated with the original author.

== Frequently Asked Questions ==

None yet. You are welcome to [ask a question](https://www.thefreewindows.com/about/contact/) yourself. 



== Screenshots ==

1. Limiting posts by word, after an approximate number of letters, linking to the full text for screenshots and downloads. CSS is used to slightly increase the spacing in reference links.



== Changelog ==

= 2.5.1 =

* Security hardening
* PHP 8.2+ compatibility improvements
* WordPress 6.7 compatibility improvements
* XSS mitigation
* Nonce verification added
* Escaping and sanitization improvements
* PHP warning prevention

= 2.5 =

* Adds SSL support.

= 2.1 =

* Fixes minor code issues.

= 2.0 =

* Added option to let a post be shared.

= 1.6 =

* Minor code fix.

= 1.5 =

* Added support of UTF-8 cuts. Use this version if you get a question mark at the end of a word.

= 1.1 =

* Secondary organizing improvements.

= 1.0 =

* First release!


== Upgrade Notice ==

2.1

Minor code improvements.

2.0

Added option to let a post be shared.

1.6

Minor code fix.

1.5

Support of UTF-8 cuts.

1.1

Secondary organizing improvements. You do not need to upgrade to 1.1

1.0

First release!
