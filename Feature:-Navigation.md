## Navigation Arrows

Navigation arrows are used to trigger `slider.el.next()` or `slider.el.prev()` [commands](https://github.com/lukeed/bee3d/wiki/Commands#event-commands). In order to use these, you must enable the [option](https://github.com/lukeed/bee3d/wiki/Options#navigation) and include the markup, found below. 

### Markup

Default navigation markup. Must be nested within the Bee3D slider parent.

```html
<article class="bee3D--parent">
    <!-- Slides Markup Here -->

    <!-- Navigation Arrows -->
    <span class="bee3D--nav bee3D--nav__prev"></span>
    <span class="bee3D--nav bee3D--nav__next"></span>
</article>
```

If you decide to change the markup's classes, you must specify the unique identifier for the `next` and `prev` arrow triggers. See more information [here](https://github.com/lukeed/bee3d/wiki/Options#navigation)