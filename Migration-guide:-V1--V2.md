This guide will help you to migrate your theme V1 to V2. 

# Breaking Changes

## First Slide

There is no more variation of background color for the first slide. `first-pink` and `first-red` have to be removed because it won't be used.

## Speaker Slide

If you want to use the new capabilities of the new speaker slide, you have to do thoses changes: 
* People name: 
```md
## Jean-François Garreau

to replace by 

<h2> Jean-François<span> Garreau</span></h2>
```
* Titles and socials network
```md
### CTO front

### @jefbinomed

to complete with 

### CTO front
<!-- .element: class="icon-rule icon-first" -->

### @jefbinomed
<!-- .element: class="icon-twitter icon-second" -->
```
refer you to the guide of V2 to know how to use icon

## Transition slides

* `transition-white` and `transition-center` don't exist anymore. You have to change them by `transition`
* `sfeir-bg-red` doesn't exist anymore. We recommend to replace it by `bg-pink`
* `sfeir-bg-pink` | `sfeir-bg-blue` have to be replaced by `bg-pink` and `bg-blue`
* `sfeir-bg-white-1` to `sfeir-bg-white-8` don't exist anymore, you have to remove thoses class.


# Things to do to match the Template with V2

## Modifications in package.json

Here are the addition, modifications you have to report in your package.json : 
```json5
{
  "scripts": {
    "sass": "node-sass ./scss/slides.scss -o ./css/ --source-map=true --watch=\"scss\" --recursive=\"scss\"",
    "sass-once": "node-sass ./scss/slides.scss -o ./css/ --source-map=true ",
    ...
    "copy-highlight": "cpx \"node_modules/highlight.js/styles/**/*\" \"web_modules/highlight.js/styles\" ",
    "copy-reveal": "cpx \"node_modules/reveal.js/**/*\" \"web_modules/reveal.js\" ",
    "prepare": "parallelshell \"npm run copy-reveal\"  \"npm run copy-highlight\" \"snowpack\""
  },
  ...
  "dependencies":{
    ...
    "lit-html":"^1.2.1",
    "reveal.js":"^3.9.2",
    "sfeir-school-theme":"^2.1.0"
  },
  "devDependencies":{
    ...
    "node-sass":"^4.12.0"
    ...
    "snowpack":"^1.6.0"
  },
  "snowpack": {
    "webDependencies": [
      "sfeir-school-theme/dist/**/*",
      "lit-html"
    ]
  }
```

## Migration to slides.js

Before in your index.html, you reference each markdown like this

```html
<div class="slides" data-type-show="prez">
  <section
    data-markdown="./markdown/intro/00-TITLE.md"
    data-separator="##==##"
    data-separator-vertical="##--##"
    data-separator-notes="^Notes:"
  ></section>
  ...
</div>
```

Now in `/docs/scripts/slides.js` you will only reference the path to markdown by exposing methods. The rules are simple : 1 Method per directory (chapter) and don't forget to reference your method at the end.

```javascript
// One method per module
function schoolSlides() {
  return ['00-school/00-TITLE.md', '00-school/speaker-jef.md'];
}

function introSlides() {
  return ['intro/00-TITLE.md'];
}

function formation() {
  return [
    //
    ...schoolSlides(), //
    ...introSlides() //
  ].map(slidePath => {
    return { path: slidePath };
  });
}

export function usedSlides() {
  return formation();
}
```
Copy the directory `docs/scripts/dont-touch` from the GitHub repository `sfeir-school-template` and paste it into your `docs/scripts` directory.

## Modifications in index.html

Every external dependency should reference a lib in web_modules. So here is how the imports in your `<head>` tag should look like : 

```html
<link rel="stylesheet" type="text/css" href="./web_modules/reveal.js/css/reveal.css" />
<link rel="stylesheet" type="text/css" href="./web_modules/highlight.js/styles/tomorrow.css" />
<link rel="stylesheet" type="text/css" href="./web_modules/sfeir-school-theme/dist/css/sfeir-school-theme.css"      id="theme"/>
<script type="module" src="./web_modules/sfeir-school-theme/dist/js/sfeir-theme.js"></script>
<link rel="stylesheet" type="text/css" href="./css/slides.css" id="theme-custo" />
<script type="module" src="scripts/dont-touch/reveal-config.js"></script>
``` 

Clean the `<div class="slides">` tag by removing all the sections, they would be added dynamically by the content you provide in slide.js. Here what should look your `body` tag after : 

```html
<body>
  <div class="reveal">
  <!-- Any section element inside of this container is displayed as a slide -->
    <div class="slides" data-type-show="prez">
  </div>
  <script src="./web_modules/reveal.js/js/reveal.js"></script>
</body>
```

Don't forget to change the path of reveal.js 

## Rename xxx.scss by slides.scss

## Install node modules

Update your node_modules with `npm i`. This will create a web_modules directory that you will have to commit.

## Clean unused directories

You can remove directories likes `libs`, `sfeir-theme` because everything is now pointing on web_modules directory.