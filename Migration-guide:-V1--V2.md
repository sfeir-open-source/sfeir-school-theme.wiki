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
<!-- .element: classs="icon-rule icon-first" -->

### @jefbinomed
<!-- .element: classs="icon-twitter icon-second" -->
```
refer you to the guide of V2 to know how to use icon

## Transition slides

* `transition-white` and `transition-center` don't exist anymore. You have to change them by `transition`
* `sfeir-bg-red` doesn't exist anymore. We recommend to replace it by `bg-pink`
* `sfeir-bg-pink` | `sfeir-bg-blue` have to be replaced by `bg-pink` and `bg-blue`
* `sfeir-bg-white-1` to `sfeir-bg-white-8` don't exist anymore, you have to remove thoses class.