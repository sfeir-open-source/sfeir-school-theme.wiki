## 4.0.0:

### breaking changes:

See the guide of migration [V3->V4](https://github.com/sfeir-open-source/sfeir-school-theme/wiki/Migration-guide:-V3-V4)

* Compatible with node 20, You don't have to use node 16 anymore.
* Class for images : Due to support for accessibilty, the previous syntax that let you specify classes in the alt field of image is now forbidden.
* End of two-column and two-column-layout: A new syntax is introduce to replace it
* Rework for speaker slides: You have to migrate to a new syntax
* Icon syntax change: You have to migrate to a new syntax
* Change in data-theme, ... attributes: You have to migrate to a new syntax

### Features:
* Internal rework that now use [Talk Control RevealJS extensions](https://github.com/TalkControl/talk-control-revealjs-extensions) as core engine. This introduce all those new features: 
  * Multiple columns syntax instead of two column mechanism (new syntax)
  * Rework of the UI selector by adding revealJS shortcuts
  * Code slide could all be set in medium size (default) or big size using custom properties
  * Add of new font icons librairies, addition of fontAwesome and Material Symbols. Also let the way to add your own font icon library
  * Add a new syntax for Admonitions
  * A new syntax for setting classes directly on images (if not using `element` html comment)
  * Add a new QRCode syntax
  * Add better management for "credits" notes
  * Rework speaker slide to let up to 6 badges and 4 sub informations
  * Add a new background image syntax that let you specify a background without using `slide` html comment

### Fix:

* Fix some accessibilty issue by using now a code font a11y compatible and reworking the way we put image style


## 3.2.0:

### Features:

* Add multiples configurations for `data-type-show` ([#106](https://github.com/sfeir-open-source/sfeir-school-theme/issues/106))
* Add Admonition block syntax ([#74](https://github.com/sfeir-open-source/sfeir-school-theme/issues/74))
* Add Slide Selector ([#105](https://github.com/sfeir-open-source/sfeir-school-theme/issues/105))
* Add Configuration UI ([#116](https://github.com/sfeir-open-source/sfeir-school-theme/issues/116))
* Add Copy/Paste mechanism to code blocks ([#92](https://github.com/sfeir-open-source/sfeir-school-theme/issues/92))

### Fix: 

### Security fix:

* Update reveal.js to 5.1.0
* Update highlight.js to 11.9.0
* Update sass to 1.77.6
* Update vite to 5.3.1
* Update feather-icons to 4.29.2
* Update lit to 3.1.4

## 3.1.0: 

### Features: 

* Add Green Blur Screen
* Add pdf configuration (notes availables / fragment in one shot)
* Add I18N mechanism
* Add URL configuration for : Theme / Type / I18N / Print configuration

### Fix: 

* Fix documentation for code

### Security fix:

* Update reveal.js to 4.5.0
* Update highlight.js to 11.7.0

## 3.0.0-rc-4:

### Features:

* Add conf mode 


## 3.0.0-rc-3:

### Features: 

* config: add prettierrc

### Fixs:

* fix code hilight that doesn't work for black theme
* config: export RevealJS to reuse it

## 3.0.0-rc-2:

### Features:

* add max-height support
* add link color
* styles: add credits for quote-slides

### Fixs: 

* fix vulnerabilities
* config: add sourcemap for js bundle

## 3.0.0-rc-1:

### Features:

* add mask for slides with background images
* add logo in footer

### Fixs:

* refactor dist directory and name of lib
* fix severals graphicals issues linked to original institute theme

## 3.0.0:

Migration to new graphical theme of sfeir presentations

Please consult the [migration guide](https://github.com/sfeir-open-source/sfeir-school-theme/wiki/Migration-guide:-V2--V3) to see the breaking changes and evolutions to do

### breaking changes:

* Compatible with node 16, You don't have to use node 10 anymore.
* Remove V2 dedicates backgrounds : school-presentation / transition-bg-grey-1 to 7
* Remove Sfeir-school presentation slide (useless)
* Remove underline transition slides (not available anymore in new theme because underline is everywhere)
* Remove bg-pink transition screen (pink isn't used in new theme)
* Remove color alternatives for speaker slides (not available anymore in new theme)
* Remove display of icons in speaker slides (not available anymore in new theme)

### features:

* Deprecate the previous mechanism of two-column-layout. Will be remove for a 3.1.x version
* Add a new mechanism for two-column layout simplier.
* Add a mode in html to define if the theme should be at sfeir school colors or sfeir institute colors
* Add a management of feather icons 
* Add support of code progress highliting from markdown
* Add a new background slide with blur area (use to show pause messages)
* Add a new feature to add mask on transition with image background


### bug fix: 

* Fix export to pdf. You can now export your slide to pdf version

### Security fix:

* Update node-sass to sass 1.51.0
* Update reveal.js to 4.3.0



## 2.2.0 :

### features:

* The inline code have now background for better reading
* You can now add a "credits" meta data to fix a credit at the bottom of the page

### bug fix: 

* Change the configuration of two column layout to introduce a space
* Minor visual fix with headers 

### Security fix:

* Update hightlight.js to version `10.4.1`

## 2.1.1: 

### bug fix:

* Fix load problem of the theme. Now the theme loads correctly each times

## 2.1.0: 

### features:

* List-fragment available in markdown
* Add dark background for code
* You can now have multiple badges on speaker slide
* Add helpers to play with margin-top and bottom to have easier management of image positioning

### bug fix:

* Speakers images can now be in portrait or landscape mode
* Enhanced font size for slides codes
* Fix lots of minors visuals issues to be more aligned on graphical theme


## 2.0.1:

### bug fix: 

* fix some allignement issues
* remove third party methods because no one use them

## 2.0.0:

Migration to new graphical theme of sfeir presentations

Please consult the [migration guide](https://github.com/sfeir-open-source/sfeir-school-theme/wiki/Migration-guide:-V1--V2) to see the breaking changes and evolutions to do

## 1.0.0:

Bases of the theme.

### features: 
* respect sfeir school theme
* helpers for images
* helpers for slides: speakers / intro / wifi / transitions / code / layouts
* helpers for placement 