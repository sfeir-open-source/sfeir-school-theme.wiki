This guide will help you to migrate your theme V2 to V3.

# Breaking Changes

## Remove V2 dedicates backgrounds: school-presentation / transition-bg-grey-1 to 7

### school-presentation

This slide was using to display School program and show WIFI code if it was usefull. You have two possibilities 

1. Do not replace this slide (because very few person use it and we generally skip it)
2. Use the blur slide instead

To replace by blue slide, here is what to do : 

**Old slide**

```md
<!-- .slide: class="school-presentation" -->

<div class="wifi">
    <span class="key">wifi:</span><span>SSID</span><br>
    <span class="key">mdp:</span><span>PASSWORD</span>
</div>
```

Replace it by 

```md
<!-- .slide: class="bg-blur" -->

<br>

### Wifi available 

<br>

![feather](wifi)<!-- .element: style="--icon-size:300px; --icon-color:var(--light-grey);" -->

<br>

Credentials
<!-- .element: class="center" -->
<br>

![feather big](user)<!-- .element: style="--icon-color:var(--light-grey);" --> SSID

![feather big](lock)<!-- .element: style="--icon-color:var(--light-grey);" --> PWD

```

### transition-bg-grey-1 to 7

As thoses slides were transitions slides, simply replace them by the generics transition-bg-sfeir-1 to 3. You will have to choose between 3 background. You can also if you prefer play with transition-bg-green-1 to 6.

## Remove underline transition

As the new theme only use underline transition screen. We will recommand you to migrate to the basic transition class : 'transition'. If you want a particular color, you could only compose with green or blue.

## Remove bg-pink transition screen

As pink isn't anymore in the new theme, use the correct color bg-green, bg-white,bg-blue in remplacment.

## Remove color alternative for speakers slides

Nothing to do because the meta data will not be use. So it's better to clean your html

```md
<!-- .slide: class="speaker-slide blue" -->

or 

<!-- .slide: class="speaker-slide green" -->

or 

<!-- .slide: class="speaker-slide pink" -->
```

is to replace by 

```md
<!-- .slide: class="speaker-slide" -->
```

## Remove display of icons in speaker slides

You could do nothing because meta data will not be render or you can clean your code

```md
<h2>Jean-François<span> Garreau</span></h2>

### CTO front
<!-- .element: class="icon-rule icon-first" -->

### @jefbinomed
<!-- .element: class="icon-twitter icon-second" -->

### fake.email@sfeir.com

<!-- .element: class="icon-mail icon-third" -->
```

to replace by (warning, don't clean icon-role, it is use to identify the rule of speaker)

```md
<h2>Jean-François<span> Garreau</span></h2>

### CTO front
<!-- .element: class="icon-role icon-first" -->

### @jefbinomed
<!-- .element: class="icon-second" -->

### fake.email@sfeir.com

<!-- .element: class="icon-third" -->
```

# Things to do to match the Template with V3 

## Modifications in package.json

Here are the addition, modification you have to report in your package.json

```json
{
  "scripts": {
    "sass": "sass src/scss/sfeir-school-theme.scss:demo/dist/css/sfeir-school-theme.css --source-map --watch",
    "sass-once": "sass src/scss/sfeir-school-theme.scss:demo/dist/css/sfeir-school-theme.css --source-map",
    ...
    "copy-feather": "cpx \"node_modules/feather-icons/**/*\" \"web_modules/feather-icons\" ",
    "prepare": "parallelshell \"npm run copy-reveal\"  \"npm run copy-highlight\" \"npm run copy-feather\" \"snowpack\""
  },
  ...
  "dependencies":{
    ...
    "feather-icons": "^4.29.0",
    "highlight.js": "^10.4.1",
    "lit-html":"^2.2.7",
    "reveal.js":"^4.3.0",
    "sfeir-school-theme":"^3.0.0"
  },
  "devDependencies":{
    ...
    "sass": "^1.51.0",
    ...
    "snowpack":"^1.6.0"
  }...
```

## Modifications in index.html

### Addition of feather library

```html
<html>
<head>
 <script src="./web_modules/feather-icons/dist/feather.min.js"></script>
</head>
</html>
```

### Update link to RevealJS V4

The last version of RevealJs should be initialized in a different way. As every school is no configure by a reveal-config.js script, you will have to update it and change the way it is import in html

**index.html**
```html
<html>
  <body>
	<div class="reveal">
		<!-- Any section element inside of this container is displayed as a slide -->
		<div class="slides" data-type-show="prez">
		</div>
	</div>
	<script type="module" src="./scripts/dont-touch/reveal-config.js"></script>
  </body>
</html>
```

**reveal-config.js**

```javascript
import { renderSlides } from './import-slides.js';
import { usedSlides } from '../slides.js';
import Reveal from '../../web_modules/reveal.js/dist/reveal.esm.js';
import RevealMarkdown from '../../web_modules/reveal.js/plugin/markdown/markdown.esm.js';
import RevealZoom from '../../web_modules/reveal.js/plugin/zoom/zoom.esm.js';
import RevealNotes from '../../web_modules/reveal.js/plugin/notes/notes.esm.js';
import RevealHighLight from '../../web_modules/reveal.js/plugin/highlight/highlight.esm.js';
import RevealSfeirTheme from '../../web_modules/dist/js/sfeir-theme.js'

(() => {
  const importSlideElement = document.querySelector('.slides');
  renderSlides(importSlideElement, usedSlides());

  setTimeout(() =>

  Reveal.initialize({
    controls: true,
    progress: true,
    history: true,
    center: false,
    width: 1929,
    height: 1080,
    pdfMaxPagesPerSlide: 1,
    markdown: {
      smartypants: true
    },
    plugins: [
      // Optional libraries used to extend on reveal.js
      RevealMarkdown, RevealSfeirTheme, RevealZoom, RevealNotes, RevealHighLight,
    ]
  }).then(() => {
    Reveal.configure({
      theme: Reveal.getQueryHash().theme, // available themes are in /css/theme
      transition: Reveal.getQueryHash().transition || 'none', // default/cube/page/concave/zoom/linear/fade/none
    })
  })


    
  );
})();

```


## Install node module

As the new version of node supported is 16, you will have to update your node_modules with `npm i`.