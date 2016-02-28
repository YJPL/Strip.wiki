Welcome to the Silent-Comics-WordPress-Theme wiki!

**Few words of warning**
*The theme is not optimized for production yet, but feel free to grab a copy and test it. If you are a WordPress developer, and can do a theme review, that would be awesome.*

## Theme Aim and Focus 
SilentComic is a theme to showcase and manage online comics with WordPress. Easy to use, distraction free and responsive. Designed for large images, galleries and continuous stories, optimised for fullscreen mode on desktop computers, mobile and tablets. Its main function is a comic post format with basic navigation for web comics. It will display comics in ascending or descending order (scroll) or one panel at a time, as a WP gallery in one post (card). In this logic, each story reads either panel by panel or page by page. The theme will handle different series or one-offs, sorted under the custom taxonomy “story”. A comics post without category will default to “draft”. Blog features: one column, simple typography, and post-formats. Non obtrusive commenting (toggle on & off). Four columns footer widget, no sidebars. 

## Features:  
*white, light, one-column, fixed-layout, responsive-layout, custom-background, custom-colors, custom-header, custom-menu, featured-images, flexible-header, post-formats, editor-style*
Minimal look, custom posts format for comics, no sidebar, large images. Custom login page. Large body text set in [Fenix](http://tipotype.com/fenix/), all headings set in Futura.
Light-weight theme, tested with the latest WordPress version 4.5-alpha-36414. 

![Custom Login Page](http://silentcomics.com/images/custom_login_2.5.6.7.png)

_Custom login page_

## Optimised for Mobile

But still testing.

## Installation

1. Download the WIP [SilentComics Theme from GitHub](http://j.mp/SilentComics-WP) 

2. Upload SilentComics directory into your WordPress installation’s theme folder (wp-content/themes).

3. In the WordPress backend, find and activate the theme under *Appearance* —> *Themes*. 

## Setup

1. Create your menus and submenus. You can add a header image, a background image and change the theme’s background colour.

2. To use your own logo, you need to edit header.php. Replace the Base64 code found in library/inline-logo.svg.php with your own logo. Call your logo in header.php replacing this line: `<?php get_template_part('library/inline', 'logo.svg'); ?>`. You can also remove that line and not bother about a logo at all, if you want to use the site text title instead.

3. To publish a comic you can post under “comic” or “add a new comic”. Add a story name to sort comics by titles for multiple stories. Each series will live in a loop of its own. The default for unclassified comic stories is “draft”. There is an archive page template for all comic stories taxonomies: archive-comic.php. Since the theme has archive ordered by term, you can have any comics story archive on its own page. You need to create your own taxonomy-$taxonomy-$term.php manually for each story, after taxonomy-story-draft.php. e.g. if you created a story called “New”, you must add a file taxonomy-story-new.php. A “new” title link will show in the left hand side above each individual “new” comic posts. This will take you to page displaying all “new” comics in ascendant order. You can change the order in the template. The url will be http://yoururl/story/new

4. Post each comic episode as a single image or several images to form one comic. The theme allows for high resolution pictures. For large images, the recommended width is 1920px. The theme uses native WordPress galleries for galleries posted in comics and regular posts. Clicking on one image will take the user to a single image page. So a comics can read panel by panel. You can go to the next single panel by click or keyboard navigation (left and right arrows). 

![A two columns comic post](http://silentcomics.com/images/2-columns-gallery_comic.png)
_Example, a two columns comic post_

Clicking on one image will take the user to one single image—so the story can read panel by panel. Navigate by click or keyboard arrows.

![Single panel / image view](http://silentcomics.com/images/single_panel-image-view_02.png)
_Single panel/image view_

For galleries, you can use an image slider plugin instead of the single image page. Based on tests, I would recommend RoyalSlider or Portfolio Slideshow Pro.

![RoyalSlider panel view](http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view.jpg)
_RoyalSlider panel view_

![RoyalSlider panel view](http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view-02.jpg)
_RoyalSlider panel view — transition_

You can use the widget to display four columns above the footer. 

![customise dashboard](http://silentcomics.com/images/customise-dashboard.jpg)
_Customise_

## Known issues

- As far as comics editing and management capabilities go, the functions are basic. This is due to my limited coding ability but also by design. The fewer features, the better. 
- Comics navigation: the `<title>` link shows up in the middle of the page beneath the comic. An episode’s title (comic post) should not be too long so the navigation doesn’t break on mobile. 
- The theme does not serve smaller images files for mobile[^1].
- Styling: CSS stylesheet needs more work. 
- Theme-check WordPress recommands placing custom post types in plugins, not in themes. Because the theme uses the register_taxonomy() function it doesn’t pass theme-check. Writing a plugin and releasing a simpler version of the theme without the CPT is the next step.
- Architecture: There might be a better way to sort through all the different comics.
- UI improvements needed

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
- [x] Improve mobile viewing ✓⚡︎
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
- [x] Lots of small css tweaks and fixes ✓⚡︎
- [x] Design a consistent colour scheme!!! ⚡︎
- [ ] Redesign the whole theme from scratch using *Less* or *Sass* to ease future maintenance
- [ ] Add `<picture>`element support for responsive images. See [picturefill.js + WP](http://www.taupecat.com/2014/05/picturefill-js-wordpress/)
- [ ] Functions.php has a “print” tag — the function to allow users to pick panels and order prints needs to be implemented from there
- [ ] Fix compatibility issues for Internet Explorer & other browsers
- [ ] Split the comic functions from the theme in a separate plugin, in compliance with WP best practices
- [x] Clean markup: trim unused code ✓⚡︎
- [x] Implement speed, reduce queries, correct gross mistakes, etc.
- [ ] 	…

### VS 2.5.6.9 — To do

**CSS fixes:**
- ~~Keep CSS styling under 2000 lines~~ — Stretch goal: Reduce CSS styles to 1800 lines or less
- Style sticky post 
- ~~Enhanced branding position~~
- ~~BASE64 SVG Logo consistent with theme colour~~
- ~~Changed ```.entry-meta``` to prevent content overflow on medium screens~~
- ~~Add a proper line height in comments~~
- ~~Fine tune comics navigation bar for small screens~~
- Center image navigation on first and last image from a gallery
- Make the comic navigation bar cross browsers compatible (this probably call for additional stylesheets for IE)
- search box & input boxes styling & concistency
- ~~Fine tune WooCommerce styling~~ 
- ~~Discrepancy in header on WooCommerce cart page (logo & header elements change size)~~
- Enhancement: 404 calendar display and tables
- ~~Main widget calendar styles~~
- Add pixel fallback for REM declarations 
- Fix empty right space in galleries to fall 100% within the wrap
(4px instead of 6px or redo the math)
- html5 full screen Video obstructs text in video format posts — however it is possible to add text under a video in standard format. The video format can be used when full screen is the goal.
- Enqueue CSS for MailChimp for WordPress plugin properly so you can put an otional stylesheet that only gets used if the plugin is activated.

**PHP fixes:**
- ~~pre_get_post should be changed to exclude comics from is_home~~ (blog pages)
- reduce queries even more for speed and efficiency 
- set transients for story_term, set transient for menus & widgets (Partial solution through *GWP Widget Cache* plugin)
- ~~first image in post click goes to post // use this to display (set to later version)~~ 
- ~~archive in a grid (set to later version)~~
- Improve comments toggle
- html5 full screen Video obstructs text (we can live with it — video with comment can be posted in standard format, video format can be used when full screen is the goal)
- set transients for story_term, set transient for menus & widgets (Partial solution through plugin)
- first image in post click goes to post // use this to display (set to later version) 
- ~~Better WooCommerce integration (remove clutter on non e-commerce pages) see [http://gregrickaby.com/remove-woocommerce-styles-and-scripts/](http://gregrickaby.com/remove-woocommerce-styles-and-scripts/) — done using Devin Walker’s snippet. See: [https://wordimpress.com/how-to-load-woocommerce-scripts-and-styles-only-in-shop/](https://wordimpress.com/how-to-load-woocommerce-scripts-and-styles-only-in-shop/) and: [https://gist.github.com/DevinWalker/7621777](https://gist.github.com/DevinWalker/7621777~~)
- ~~Set ```set_posts_per_page``` on WooCommerce page~~
- ~~Monthly archive only diplay the last post in each month~~

**JS fixes**
- ~~enqueue customizer.min.js~~
- customizer.js error: ```'wp' is not defined. — column 15```
- Implement keyboard-image-navigation.js to go to next image on click
- Fallback for RoyalSlider: galleries should remain visible if JavaScript is disabled
- Improve comments toggle
- navigation.js: 
```function toggleFocus() { 'toggleFocus' was used before it was defined. — column 25```

## Code review needed

Do you know how this theme can be improved? 

Please send your findings and suggestions over to hoa // @ // silent-comics.com. 

Want to help in any other way? You are more than welcome to [support this project ♥](http://silentcomics.com/subscribe/). *Thank you!*

![See you again!](http://silentcomics.com/images/silentcomics_featured-015.png)