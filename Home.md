# Welcome to the jAni wiki!
This page will serve as a quick start guide, which means very (_very_) summarized.
## Getting started
In order to start using this library you only need two things:
* A `Keyframes` object.
* An `Animation` object.

Alternatively, you can also use an `Animator` object if you wish to implement custom logic.

All you need to do is create an instance of `Keyframes` (either by instantiating it or parsing a string) and then pass it to the `Animation` constructor, along with the animation duration and initial delay; override the proper `update()` method (the one that matches the `Keyframes` type) and use the `play()` method of your animation. All done!

If none of that made sense to you and you don't want to waste time figuring it out yourself, use the links below to read the detailed info about it. I'll try to go into great detail, so it might look a little complicated, but I promise it's pretty easy.

### [Keyframes class](https://github.com/Z3R0x24/jani/wiki/Keyframes-class)
### Animation class [WIP]
### Animator class [WIP]
### Tween class [WIP]
### Easing interface [WIP]