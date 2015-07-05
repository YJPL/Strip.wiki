Welcome to the Silent-Comics-WordPress-Theme wiki!

## A few words of warning
The theme is not optimized for production yet, but feel free to grab a copy an test it. If you are a WordPress developer, and can do a theme review, that would be awesome.

## Theme Aim and Focus 
The aim of the theme is to be a clutter-free receptacle for comics. It can display large images, galleries or slideshow that will resize on mobile and tablets. Its main function is a comic post format with simple navigation for comics. You can upload a comic page by page or display panels as a WP gallery on a post. In this logic, the theme can read a story panel by panel or page by page. The theme enables series or one-off stories thanks to the custom taxonomy “story”. If no category is set for a comic story, the comic post will default to “draft”. One column blog with simple typography, supporting post-formats (e.g. video, audio). Three columns footer widget, no sidebars.  

## Features:
*white, light, one-column, fixed-layout, responsive-layout, custom-background, custom-colors, custom-header, custom-menu, featured-images, flexible-header, post-formats, editor-style*
Minimal look, custom posts format for comics, no sidebar, large images. Custom login page. Large body text set in [Fenix](http://tipotype.com/fenix/). All headings are in Futura, as on this blog.
The theme is light-weight and works fine with the latest WordPress version (4.3.0). 

![Custom Login Page](http://silentcomics.com/images/Custom-Login.png)

_Custom login page_

## Optimised for Mobile

## Getting started / Code Review
The theme is not optimised for production yet, but feel free to grab a copy an test it. If you are a WordPress developper, and can do a theme review, that would be awesome.
{: .notice}

<div markdown="0"><a href="http://j.mp/SilentComics-WP" class="btn btn-noir pull-right">WIP SilentComics Theme — Download from GitHub</a></div>

1. Download [SilentComics WIP](https://github.com/SilentComics/Wordpress-Theme-for-Silent-Comics)

2. Zip SilentComics and upload as new theme into your WorPress dashboard

3. Create your menus and submenus, you can add a header image, a background image and change the background colour.

4. Until a vanilla version exists, you have to edit header.php to use your own logo. Replace the Base64 code¹ and insert your own logo—you could use [Mobilefish’s Base64 Encoder](http://www.mobilefish.com/services/base64/base64.php “Mobilefish’s Base64 Encoder”) to encode a SVG file. 

5. To publish a comic you just need to post as “comic” or add a new comic. To sort comics by story titles, if you want multiple stories, just add a story name. Each series will live in a loop of its own. There is a custom taxonomy-story-draft.php. This is the default unclassified comic stories. Uncategorized stories will automatically be sorted as “draft”.
The comic stories taxonomies are called by archive-comic.php. You will have to create your own taxonomy-$taxonomy-$term.php manually for each story, after taxonomy-story-draft.php.e.g. if you create a story called “New”, you’ll need to add a file taxonomy-story-new.php. A story title will show in the left hand side above the comic posts, so it’s best to keep titles reasonably short.

7. Now you decide. You can post each comic episode as a single image. Or, if you post several images in one comic. They will display nicely, taking advantage of the built-in WordPress gallery function. 

<figure>
	<img src="http://silentcomics.com/images/3-columns-gallery.jpg"></a>
	<figcaption>e.g. a three columns comic post</figcaption>
</figure>

Clicking on one image will then take the user to one single image—so the story can read panel by panel. This allows navigation by click and by keyboard.

<figure>
	<img src="http://silentcomics.com/images/panel-image-view.jpg"></a>
	<figcaption>Single panel/image view</figcaption>
</figure>

Or, if you have multiple images per comic post, you can also use an image. I have tested and would recommend RoyalSlider or Portfolio Slideshow Pro (see above).

<figure>
	<img src="http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view.jpg"></a>
	<figcaption>RoyalSlider panel view</figcaption>
</figure>

<figure>
	<img src="http://silentcomics.com/images/800X1280_RoyalSlider-Panel-view-02.jpg"></a>
	<figcaption>RoyalSlider panel view — transition</figcaption>
</figure>

8. You can use the widget to display three columns above the footer. 

<figure>
	<img src="http://silentcomics.com/images/customise-dashboard.jpg"></a>
	<figcaption>Customise</figcaption>
</figure>

¹ Replace this part: 
{% highlight html %}
<h1 class="site-title“><a href=“http://silent-comics.com" class="logo"><object type="image/svg+xml" data=“data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxOTggOTkiPjxzdHlsZT4uc3R5bGUwe2ZpbGw6ICMwMDA7fTpob3ZlciB7ZmlsbDogI2ZmY2MwMDt9OnZpc2l0ZWQge2ZpbGw6ICNmZmY7fTwvc3R5bGU+IDxwYXRoIGQ9Ik0xNS40IDQ0LjJjLTQuMSAwLTcuMS0zLjItNy42LTcuMWwtNC4xIDEuMmMxLjIgNS45IDUuOCA5LjkgMTEuOSA5LjljNi42IDAgMTItNS4xIDEyLTExLjggYzAtNi4xLTQuMi04LjYtOS4yLTEwLjdsLTIuNS0xLjFjLTIuNi0xLjItNi0yLjctNi02YzAtMy41IDIuOS01LjkgNi4zLTUuOWMzLjIgMCA1LjEgMS41IDYuNiA0LjFsMy40LTIuMmMtMi0zLjctNS42LTUuOS05LjktNS45IGMtNS43IDAtMTAuNyAzLjgtMTAuNyA5LjdjMCA1LjUgMy44IDcuNyA4LjMgOS44bDIuMyAxYzMuNSAxLjYgNyAzLjEgNyA3LjZDMjMuMyA0MS4xIDE5LjUgNDQuMiAxNS40IDQ0LjJ6Ii8+PHJlY3QgeD0iNDIuNSIgeT0iOS40IiB3aWR0aD0iNC4zIiBoZWlnaHQ9IjM4LjIiLz48cG9seWdvbiBwb2ludHM9IjYzLjYsOS40IDYzLjYsNDcuNSA3OC4zLDQ3LjUgNzguMyw0My42IDY3LjgsNDMuNiA2Ny44LDkuNCIvPjxwb2x5Z29uIHBvaW50cz0iMTExLjQsMTMuMyAxMTEuNCw5LjQgOTEuNiw5LjQgOTEuNiw0Ny41IDExMS40LDQ3LjUgMTExLjQsNDMuNiA5NS45LDQzLjYgOTUuOSwyOC42IDExMSwyOC42IDExMSwyNC43IDk1LjksMjQuNyA5NS45LDEzLjMiLz48cG9seWdvbiBwb2ludHM9IjE1Ny4zLDM4LjkgMTI3LjUsNy44IDEyNy41LDQ3LjUgMTMxLjgsNDcuNSAxMzEuOCwxOC4xIDE2MS41LDQ5LjIgMTYxLjUsOS40IDE1Ny4zLDkuNCIvPjxwb2x5Z29uIHBvaW50cz0iMTc1LjIsMTMuMyAxODQuNCwxMy4zIDE4NC40LDQ3LjUgMTg4LjcsNDcuNSAxODguNywxMy4zIDE5OCwxMy4zIDE5OCw5LjQgMTc1LjIsOS40Ii8+PHBhdGggZD0iTTE5LjkgOTAuM2M0IDAgOC4xLTEuNCAxMS40LTMuN3YtNS4zYy0zIDMtNy4yIDUuMS0xMS41IDUuMWMtOC41IDAtMTUuNS03LjQtMTUuNS0xNS44IGMwLTguNCA2LjktMTUuOCAxNS40LTE1LjhjNC40IDAgOC42IDEuOSAxMS42IDUuMXYtNS4zYy0zLjQtMi41LTcuMS0zLjctMTEuNC0zLjdDOSA1MC45IDAgNTkuOCAwIDcwLjhDMCA4MS42IDkuMSA5MC4zIDE5LjkgOTAuMyB6Ii8+PHBhdGggZD0iTTM2LjUgNzAuN2MwIDExIDkgMTkuNyAxOS45IDE5LjdjMTAuOSAwIDE5LjktOC43IDE5LjktMTkuN2MwLTEwLjktOS0xOS44LTE5LjktMTkuOCBDNDUuNSA1MC45IDM2LjUgNTkuNyAzNi41IDcwLjd6IE01Ni40IDU0LjhDNjUuMiA1NC44IDcyIDYyIDcyIDcwLjZjMCA4LjYtNyAxNS44LTE1LjYgMTUuOGMtOC43IDAtMTUuNi03LjItMTUuNi0xNS44IEM0MC44IDYyIDQ3LjcgNTQuOCA1Ni40IDU0Ljh6Ii8+PHBvbHlnb24gcG9pbnRzPSI3OS4zLDg5LjcgODMuNiw4OS43IDg4LjUsNjMuOSA4OC42LDYzLjkgMTAwLjksOTEuMiAxMTMuMiw2My45IDExMy4zLDYzLjkgMTE4LjIsODkuNyAxMjIuNSw4OS43IDExNC44LDQ5LjQgMTAwLjksODEuNCA4Nyw0OS40Ii8+PHJlY3QgeD0iMTI3LjUiIHk9IjUxLjUiIHdpZHRoPSI0LjMiIGhlaWdodD0iMzguMSIvPjxwYXRoIGQ9Ik0xNTYuOSA1NC44YzQuNCAwIDguNiAxLjkgMTEuNiA1LjF2LTUuM2MtMy40LTIuNS03LjEtMy43LTExLjQtMy43Yy0xMC45IDAtMTkuOSA5LTE5LjkgMTkuOSBjMCAxMC44IDkuMSAxOS42IDE5LjkgMTkuNmM0IDAgOC4xLTEuNCAxMS40LTMuN3YtNS4zYy0zIDMtNy4yIDUuMS0xMS41IDUuMWMtOC41IDAtMTUuNS03LjQtMTUuNS0xNS44IEMxNDEuNiA2Mi4yIDE0OC40IDU0LjggMTU2LjkgNTQuOHoiLz48cGF0aCBkPSJNMTg1LjcgODYuNGMtNC4xIDAtNy4xLTMuMi03LjYtNy4xbC00LjEgMS4yYzEuMiA1LjkgNS44IDkuOSAxMS45IDkuOWM2LjYgMCAxMi01LjEgMTItMTEuOCBjMC02LjEtNC4yLTguNi05LjItMTAuN2wtMi41LTEuMWMtMi42LTEuMi02LTIuNy02LTZjMC0zLjUgMi45LTUuOSA2LjMtNS45YzMuMiAwIDUuMSAxLjUgNi42IDQuMWwzLjQtMi4yYy0yLTMuNy01LjYtNS45LTkuOS01LjkgYy01LjcgMC0xMC43IDMuOC0xMC43IDkuN2MwIDUuNSAzLjggNy43IDguMyA5LjhsMi4zIDFjMy41IDEuNiA3IDMuMSA3IDcuNkMxOTMuNiA4My4zIDE4OS44IDg2LjQgMTg1LjcgODYuNHoiLz48cmVjdCB5PSI5NyIgd2lkdGg9IjE5OCIgaGVpZ2h0PSIyIi8+PHJlY3QgeT0iMCIgd2lkdGg9IjE5OCIgaGVpZ2h0PSIyIi8+PC9zdmc+"></object></a></h1> <h2 class="site-description"><?php bloginfo( 'description' ); ?></h2>
{% endhighlight %}