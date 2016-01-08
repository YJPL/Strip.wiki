Welcome to the Silent-Comics-WordPress-Theme wiki!

## A few words of warning
The theme is not optimized for production yet, but feel free to grab a copy and test it. If you are a WordPress developer, and can do a theme review, that would be awesome.

## Theme Aim and Focus 
This theme aims to be a simple to use receptacle for online comics. Simple to use, distraction free, responsive. Designed to display large images, galleries and continuous stories on desktop computers, mobile and tablets. Its main function is a comic post format with basic navigation for webcomics. Ideal for large images, galleries and continuous stories. Display comic pages in ascending or descending order (scroll) or one panel at a time, as a WP gallery in one post (card). In this logic, the theme can read a story panel by panel or page by page. Multiple stories: the theme enables series or one-off stories thanks to the custom taxonomy “story”. If no category is set for a comic story, the comic post will default to “draft”. One column blog with simple typography and post-formats support. Non obtrusive commenting (toggle on & off). Four columns footer widget, no sidebars. 

## Features:
*white, light, one-column, fixed-layout, responsive-layout, custom-background, custom-colors, custom-header, custom-menu, featured-images, flexible-header, post-formats, editor-style*
Minimal look, custom posts format for comics, no sidebar, large images. Custom login page. Large body text set in [Fenix](http://tipotype.com/fenix/), all headings set in Futura.
Light-weight theme, tested with the latest WordPress version 4.4-beta2-35490. 

![Custom Login Page](http://silentcomics.com/images/Custom-Login.png)

_Custom login page_

## Optimised for Mobile

But still testing.

## Installation

1. Download the WIP [SilentComics Theme from GitHub](http://j.mp/SilentComics-WP) 

2. Upload SilentComics directory into your WordPress installation’s theme folder (wp-content/themes).

3. In the WordPress backend, you should now find the theme under *Appearance* > *Themes*. 

4. Activate theme

## Setup

1. Create your menus and submenus, you can add a header image, a background image and change the background colour.

2. To use your own logo, you need to edit header.php. Replace the Base64 code found in library/inline-logo.svg.php with your own logo. You can then call your logo in header.php replacing this line: `<?php get_template_part('library/inline', 'logo.svg'); ?>` You can also remove that line and not bother about a logo at all, if you want to use the site text title instead.

3. To publish a comic you can post under “comic” or “add a new comic”. Add a story name to sort comics by titles for multiple stories. Each series will live in a loop of its own. There is a custom taxonomy-story-draft.php that is the default for unclassified comic stories. UThese will automatically be sorted as “draft”. The comic stories taxonomies are called by archive-comic.php (needs re-write). You will have to create your own taxonomy-$taxonomy-$term.php manually for each story, after taxonomy-story-draft.php.e.g. if you create a story called “New”, you’ll need to add a file taxonomy-story-new.php. A story title will show in the left hand side above the comic posts.

4. Now you can post each comic episode as a single image or several images to form one comic. They will display nicely taking advantage of the built-in WordPress gallery function. 

![A three columns comic post](http://silentcomics.com/images/3-columns-gallery.jpg)
_Example, a three columns comic post_

Clicking on one image will then take the user to one single image—so the story can read panel by panel. This allows navigation by click and by keyboard.

![Single panel / image view](http://silentcomics.com/images/panel-image-view.jpg)
_Single panel/image view_

Or, if you have multiple images per comic post, you can also use an image. I have tested and would recommend RoyalSlider or Portfolio Slideshow Pro (see below).

![RoyalSlider panel view](http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view.jpg)
_RoyalSlider panel view_

![RoyalSlider panel view](http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view-02.jpg)
_RoyalSlider panel view — transition_

You can use the widget to display three columns above the footer. 

![customise dashboard](http://silentcomics.com/images/customise-dashboard.jpg)
_Customise_

## Known issues

- [ ] As far as comics editing and management capabilities go, the functions are very basic. In part by design: why complicate things by adding useless features? But also due to my limited coding experience. 
- [ ] Comics navigation: the `<title>` link will show up in the middle of the page beneath the comic. An episode’s title (comic post) should not be too long so the navigation doesn’t break on mobile.
- [ ] If a comic post is uncategorised it will return an error when `WP_DEBUG` is *true*. The comics are sorted by custom taxonomy “story”; so before adding your own story titles, you should add a “draft” category in the “story” box. From there on if you forget to assign a category to your comic post, comics that are not categorized will then fall as “story draft” without prompting any error.
- [ ] The theme does not (yet) serve smaller images files for mobile as I have not figured the best way to do that.
- [ ] On the blog side, post formats styling is not 100% completed. Styles for headings, typography rules etc. needs more work. 
- [ ] If after changing theme or re-activating the theme, your comics posts won’t show, go to Setting > Permalinks > Save, which will refresh the installation. This shouldn’t happen, though, since this issue is fixed by [Flushing Rewrite on Activation](https://codex.wordpress.org/Function_Reference/register_post_type#Flushing_Rewrite_on_Activation) ✓) 

## To do:
✓ = *done* ✓⚡︎ = *partially done*. **Blank** indicates *room for improvement / work to be done*.
{: .notice}
- [x] Modify navigation to show first, previous, next, last webcomic post ✓
- [ ] Improve custom post and theme logic from a user point of view ✓⚡︎
- [x] Review the navigation / pagination logic (test) ✓
- [x] Design a minimal, custom post type for comics ✓
- [x] Add and enable multiple stories by custom taxonomies ✓
- [x] improve category.php & custom comic categories—new logic uses custom taxonomies, rather than built-in categories ✓
- [x] Re-design the archive page(s) with custom taxonomies ✓
- [x] Reverse WP default order for comics archive ✓
- [x] Page grid to display books / episodes if not in archive
- [x] Add columns for extra large images ✓
- [x] Fix 3 columns footer widget media queries ✓
- [x] Fix or remove sidebar (there should be no sidebar) ✓
- [x] Style single images navigations (e.g. for separate panels) ✓⚡︎
- [ ] Improve mobile viewing ✓⚡︎
- [x] Fix mobile menu ✓
- [ ] Improve comments JS, PHP & CSS ✓⚡︎
- [X] Improve 404 page ✓⚡︎
- [x] Improve image.php -> Fix image per image comic posts navigation, navigate through images within the same post. Goes to next image on click or keyboard (keyboard navigation enabled) 
- [ ] Implement search for custom taxonomies ⚡︎
- [X] Write documentation ⚡︎
- [X] Third parties integration (e-commerce, social media, etc.) ⚡︎
- [ ] Test + feedback + implementation ⚡︎
- [ ] Add comics navigation icons; add svg symbols with png fallback
- [ ] Add icon support for [icomoon](https://icomoon.io) or [Genericons](http://genericons.com/)
- [X] Custom webfonts not loading on iPad 
- [X] Redesign header.php to improve customisation e.g. enable custom logo over header image, etc. ⚡︎ (still needs improvement)
- [X] style sticky post, pagelink and various post formats classes
- [x] WooCommerce integration / styling fixes ✓⚡︎
- [ ] Lots of small css tweaks and fixes
- [X] Design a consistent colour scheme!!! ⚡︎
- [ ] Redesign the whole theme from scratch using *Less* or *Sass* to ease future maintenance
- [ ] Add `<picture>`element support for responsive images. See [picturefill.js + WP](http://www.taupecat.com/2014/05/picturefill-js-wordpress/)
- [ ] Functions.php has a “print” tag — the function to allow users to pick panels and order prints needs to be implemented from there
- [ ] Fix compatibility issues for Internet Explorer & other browsers
- [ ] Split the comic functions from the theme in a separate plugin, in compliance with WP best practices
- [ ] Clean markup: trim unused code
- [ ] Implement speed, reduce queries, correct gross mistakes, etc.
- [ ] 	…

## Code review needed

Do you know how this theme can be improved? Please send your findings and suggestions over to hoa // @ // silent-comics.com. Thank you.

![See you again!](http://silentcomics.com/images/silentcomics_featured-015.png)