Welcome to the Silent-Comics-WordPress-Theme wiki!

**Few words of warning**
*The theme is not optimized for production yet, but feel free to grab a copy and test it. Right now this theme contains some functions (custom post type and taxonomies) that should be ported to a plugin. Until then, be warned that you will lose access to the custom posts data when changing theme. If you are a WordPress developer you can contribute by reviewing the theme.*

## Theme Aim and Focus 
SilentComic is a theme to showcase and manage online comics with WordPress. Easy to use, distraction free and responsive. Designed for large images, galleries and continuous stories, optimised for fullscreen mode on desktop computers, mobile and tablets. Its main function is a comic post format with basic navigation for web comics. It will display comics in ascending or descending order (scroll) or one panel at a time, as a WP gallery in one post (card). In this logic, each story reads either panel by panel or page by page. The theme will handle different series or one-offs, sorted under the custom taxonomy “story”. A comics post without category will default to “draft”. Blog features: one column, simple typography, and post-formats. Non obtrusive commenting (toggle on & off). Four columns footer widget, no sidebars. 

## Features:  
*white, light, one-column, fixed-layout, responsive-layout, custom-background, custom-colors, custom-header, custom-menu, featured-images, flexible-header, post-formats, editor-style*
Minimal look, custom posts format for comics, no sidebar, large images. Custom login page. Large body text set in [Fenix](http://tipotype.com/fenix/), all headings set in Futura.
Light-weight theme, tested with the latest WordPress nightly build version. 

![Custom Login Page](http://silentcomics.com/images/custom_login_2.5.6.7.png)

_Custom login page_

## Optimised for Mobile

But still testing.

## Installation

1. Download [SilentComics WIP](https://github.com/SilentComics/Wordpress-Theme-for-Silent-Comics)

2. Upload SilentComics directory into your WordPress installation’s theme folder (wp-content/themes).

3. In the WordPress backend, find and activate the theme under *Appearance* —> *Themes*. 

## Setup

1. Create your menu and submenus. You can add a header image, a background image and change the background colour.

2. To use your own logo in svg format, you need to edit header.php. Replace the Base64 code found in library/inline-logo.svg.php with your own logo. You can then call your logo in header.php replacing this line: `<?php get_template_part('library/inline', 'logo.svg'); ?>`. You can remove that line if you don’t bother about a svg logo. You can also add a custom image logo from the customizer → site identity → logo, just use the site text title or both.

3. To publish a comic you can post under “comic” or “add a new comic”. Add a story name to sort comics by titles for multiple stories. Each series will live in a loop of its own. The default for unclassified comic stories is “draft”. There is an archive page template for all comic stories taxonomies: archive-comic.php. Since the theme has archive ordered by term, you can have any comics story archive on its own page. You need to write your own `taxonomy-$taxonomy-$term.php` for each story, after `taxonomy-story-draft.php`. e.g. if you created a story called “name”, you must add a file taxonomy-story-new.php. A “new” title link will show in the left hand side above each individual “name” comic posts. This will take you to page displaying all “name” comics in ascendant order. You can change the order in the template. The url will be http://yoururl/story/name

4. Post each comic episode as a single image or several images to form one comic. The theme allows for high resolution pictures. For large images, the recommended width is 1920px. The theme uses native WordPress galleries for galleries posted in comics and regular posts. Clicking on one image will take the user to a single image page. So a comics can read panel by panel. You can go to the next single panel by click or keyboard navigation (left and right arrows). For galleries, you can use an image slider plugin instead of the single image page. Based on tests, I would recommend RoyalSlider or Portfolio Slideshow Pro. 

## Managing comics
Archive by terms -> see above

Templates:
`archive.php`
This is the archive for your regular blog posts, unless you play with functions.php to change this behaviour, the comics won’t be archived in this page. 

Comics specific archive templates:
`archive-comic.php`
This is where all your comics are archived in ascending order, by title. Pagination is set by default to the default posts per page set in WordPress dashboard > Settings > Reading `Blog pages show at most` number. You can change the `'posts_per_page'` number.

![Archive page](http://silentcomics.com/images/silentcomics_archive.png)
_Story Archive page sample_

`archive-story.php`
This is a template you can use to archive your comics in a four columns grids.
Archived by title in descending order by default. You can add a story term (your story name) to `'story'`
You can change `'posts_per_page'` number, use `-1` to retrieve all the comics. Change `'DESC'` to `'ASC'` if you want the comics to appear in chronological order, starting from the first.   

![Archive page](http://silentcomics.com/images/comic_archive.png)
_Story Archive page sample_

`archive-titles.php`
This template call all comics episodes but will only display their titles, in ascending order. It’s basically a single row of titles, grouped by stories. 

`taxonomy-story-draft.php`
The fallback for all uncategorized stories — no pagination.
You should have a category 
It’s a good reminder for your unpublished stories

`taxonomy-story-name.php` 
A sample template — replace “name” by your own story title and duplicate this template with new details for each new story

## A word about pagination.
Pagination behaviour in WordPress is a fragile thing. As in, some changes can result in unpredictable behaviour. I have tried to comment the templates to avoid unexpected results such as breaking pagination or not displaying admin dashboard as expected.

![A two columns comic post](http://silentcomics.com/images/2-columns-gallery_comic.png)
_Example, a two columns comic post_

Clicking on one image will take the user to one single image so the story can read panel by panel. Navigate by click or keyboard arrows.

![Single panel / image view](http://silentcomics.com/images/single_panel-image-view_02.png)
_Single panel/image view_

For galleries, you can use an image slider plugin instead of the single image page. Based on tests, I would recommend RoyalSlider or Portfolio Slideshow Pro.

![RoyalSlider panel view](http://silentcomics.com/images/RoyalSlider-Panel-view_01.png)
_RoyalSlider panel view_

![RoyalSlider panel view](http://silentcomics.com/images/RoyalSlider-Panel-view_transition.png)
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
- [x] Improve 404 page ✓⚡︎
- [x] Improve image.php -> Fix image per image comic posts navigation, navigate through images within the same post. Goes to next image on click or keyboard (keyboard navigation enabled) 
- [ ] Implement search for custom taxonomies ⚡︎
- [x] Write documentation ⚡︎
- [x] Third parties integration (e-commerce, social media, etc.) ⚡︎
- [ ] Test + feedback + implementation ⚡︎
- [ ] Add comics navigation icons; add svg symbols with png fallback
- [ ] Add icon support for [icomoon](https://icomoon.io) or [Genericons](http://genericons.com/)
- [X] Custom webfonts not loading on iPad 
- [x] Redesign header.php to improve customisation e.g. enable custom logo over header image, etc. ⚡︎ (still needs improvement)
- [x] style sticky post, pagelink and various post formats classes
- [x] WooCommerce integration / styling fixes ✓⚡︎
- [x] Lots of small css tweaks and fixes ✓⚡︎
- [x] Design a consistent colour scheme!!! ⚡︎
- [ ] Redesign the whole theme from scratch using *Less* or *Sass* to ease future maintenance
- [ ] Add `<picture>`element support for responsive images. See [picturefill.js + WP](http://www.taupecat.com/2014/05/picturefill-js-wordpress/)
- [ ] Functions.php has a “print” tag — the function to allow users to pick panels and order prints needs to be implemented from there
- [x] Fix compatibility issues for Internet Explorer & other browsers
- [ ] Split the comic functions from the theme in a separate plugin, in compliance with WP best practices
- [x] Clean markup: trim unused code ✓⚡︎
- [x] Implement speed, reduce queries, correct gross mistakes, etc.
- [ ] 	…

## Code review needed

Do you know how this theme can be improved? 

Please send your findings and suggestions over to hoa // @ // silent-comics.com. 

Want to help in any other way? You are more than welcome to [support this project ♥](http://silentcomics.com/subscribe/). *Thank you!*

![See you again!](http://silentcomics.com/images/silentcomics_featured-015.png)