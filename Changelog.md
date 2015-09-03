This is the complete changelog for OxyGen.
For historical purposes it's also includes the part before OxyGen: Norma 1.1 & 1.5
### Norma (pre OxyGen)
### 1.1
> * Dependencies & version required
> * Added depencies to footer settings
> * Also added koken version required to ensure that norma only runs on systems with the latest tested koken version

***

### 1.5
> * Added featured image to the header of pages, to keep consistency with essays (this can be turned of)
> * Added the featured image for the essay to the Essays listing
> * Set the opacity of the album name overlay, so you now still can see the coverpicture of the album
> * Added the img name to an overlay (as in the above)
> * Added lazy loading for album images
> * Spinner is now displayed while images is loaded
> * Added lazy loading to the images
> * Same title overlay as in albums
> * Clicking a image now opens the image directly in lightbox
> * Spinner is now displayed while images is loaded
> * Added footer to pages: two different to choose from, a big footer that is more graphic and a small footer only containing some contact info and copyright.
> * Added infinite loading to all pages loading content. When you reach the end of a page it now loads next "chunk" of content automatically, a nice loading message is displayed to inform the visitor that new content is loaded
> * Lightbox now contains a pictureinformation box with, EXIF, Copyright, Tags and more
> * Settings for what footer to show, what info to show there
> * Settings to turn of the Disqus plugin on certain pages
> * Setting to turn of the sharing on certain pages
> * Setting to choose how much content to load on every page
> * Now there is check preformed to make sure that norma is running inside latest tested koken.
> * Added a credit overlay to the index.lens (can be turned of in settings) linking back to Koken.me and John.
> * Minor fixes in some lens templates.

***

## OxyGen

### v1.9RC2
> * OxyGen is officially released to the public
> * Removed splash templates
> * And moved slideshow source to settings

***

### v1.9RC3
> * Fixed harcoded RSS labels in footer
> * Added option to disable images open in lightbox
> * Moved around some settings
> * Album categories should work now?
> * Images settings

***

### v1.9RC4
> * Missed to add "settings and icon" to a segment!

***

### v1.9.0
> * Update README.md

***

### v1.9.1
> * Added a third nav group that is display in the lower right of the index page to let German users comply with regulations in a easy and non-obtrusive way.

***

### v1.9.3
> * Added a third logo/site title option that is a combination of them both On index the logo is displayed, on all other pages the site title with a smaller logo inline is displayed. This combination option can be seen on varoystrand.se
> * Option to set the logo/site title to fixed (it scrolls with the page) or absolute (it stays when scrolling down the page).
> * Added a fallback text to the slideshow if now content is found in the chosen source.
> * Changed the credit url for OxyGen to point to the documentation page on varoystrand.se instead of the root.
> * Credit now also displays the theme description on mouse over.

***

### v2.0.0RC1
> * added one more aspect ratio

***

### v2.0.0
> * Added a third logo/site title option that is a combination of them both
> * On index the logo is displayed, on all other pages the site title with a smaller logo inline is displayed.
> * This combination option can be seen on varoystrand.se
> * Option to set the logo/site title to fixed (it scrolls with the page) or absolute (it stays when scrolling down the page).
> * Added a opacity setting to logo, sitetitle, sitetitle combination and the regular menu.
> * Added a fallback text to the slideshow if now content is found in the chosen source.
> * New menu options: The regular menu collapsed (default), The regular menu expanded, A slidein sidebar that automatically expand/collapse on mouse over/out (very experimental use it at your own risk) This is a option in the theme settings
> * Tags are now fully functional!
> * Album grid: It's now possible to disable the imagename when hovering over.
> * Fixed a bug with Editorial images that rendered a blank content.lens if hide_editorial_img was false (default).
> * Footer: Fixed a formating bug when not filling out any personal info.
> * OxyGen is fully compatible with Daniel Mullers excellent lightbox replacement: PhotoSwipe.
> * Changed the credit url for OxyGen to point to the documentation page on varoystrand.se instead of the root.
> * Credit now also displays the theme description on mouse over.
> * Fixed some JS-errors that haunted me.
> * The timeline got a minor update: hens the timeline divider...

***

### v2.0.1
> * tags.lens now uses infinite loading and listens to the load limit set in admin
> * tagline settings does nothing for the moment: it docent play well with the slidein sidebar menu: so i deactivated the tagline
> * Fixed some spelling errors in info.json
> * Tweaked the credit links to make them even less intrusive for those who like to show them
> * Stopped using Githubs own archives for releases since they contain periods (.) that makes Koken not load the theme

***

### v2.0.2
> * Replaced hardcoded stuff with variables
> * Removed the tar.gz archives since 99% downloads the .zip file
> * Added option to donate directly from the theme it self (this is ONLY visible to the admin, your visitors wont see anything!!!!!)

***

### v2.0.6
> * Added some "logic" to the combi title option.
> * Now it checks if there is any image attached, if not it uses the ordinary site title css.
> * Made some minor changes to the sets.lens to clarify that we are clicking on a album: not an image.
> * Added option to turn of date in album.lens
> * Added option to turn of the donation box (if you have donated... ;) )
> * Extended the album cover options, you can now set the background opacity and text color your self.

***

### v2.0.7
> * Fixed a bug introduced in v2.0.6 that affected the setting of album cover font color and opacity.

***

### v2.0.8
> * German translation!
> * Option to change the style of the down arrow in the covers.
> * Option to change min & max size together with letter spacing in album cover title.
> * Image map added, outputs the 100 latest images on a map. Settings for the map can be found in the theme setting pane (Misc). A example map can be seen here: http://varoystrand.se/map/
> * albums.lens make it clear that the link refers to an album.
> * Fixing bug #30 categories.lens shows no content.
> * categories.lens now shows content from images. essays and albums. Still need to polish the output a bit, but it is functional as of now.
> * Fixing the menu bug that been there since the Norma-days.
> * Various bugs and things "not worth mentioning"
> * Fixed the bug where content.lens wont show the image if "hide editorial images" was not enabled: https://github.com/BlackSkorpio/OxyGen/commit/b8af196f86399be4f9517393bafff6ada902a9f2#comments

***

### v2.1.0
> * Swedish translation
> * Automatic version check! (Cred: @Hard-One )
Now OxyGen preforms a check if your running the latest version, if not you will be notified (in Admin->Site->Home) with the option to jump over to the OxyGen thread.
An option to preform a automatic install as the themes from koken.me is "in the works"
> * Categories and tags got them self a new style, and is now fully functional!
> * Essay.lens now also displays the tags and categories assigned
> * The bug in IE where the image grid in album.lens and albums.lens only showing two columns instead of three is fixed (Cred: @iamdave210 )
> * Moved around some "stuff" in content.lens to make sure images is displayed as expected
> * Fixed a bug where the "donation pop-up" did not display if there where no images in the assigned Pulse source (Cred: @Hard-One )
> * EXIF settings can now be set individually for each template
> * Added fixed size to the footer containers, so things docent move around the whole screen.
> * Removed references to PJAX, since this is not used.
> * Social icons in footer is now centered

***

