The Bee3D configuration options. These are passed in as the second parameter to the `Bee3D()` function. Check out the [example](#example) below for more.

### Basic Options

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| wrapper | element | document.body | main wrapper, watches for gestures |
| selector | string | '.bee3D--slide' | slides' selector class |
| effect | string | 'coverflow' | scroll class to apply: <br>coverflow, classic, cube, carousel, concave, wave, arc, spiral-left, spiral-right |
| focus | integer | 0 | slide to focus on init |

### Listeners

Interactions/Inputs that we want the slider to listen to.

All options below are wrapped in a `listeners` object

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| keys | boolean | false | keyboard keys |
| touches | boolean | false | touch/swipe (mobile) |
| clicks | boolean | false | click non-active slides to show |
| scroll | boolean | false | mouse scroll wheel |
| drag | boolean | false | mouse drag/swipe |


### Navigation

If the slider is to use the navigation arrows. 
*Note: You must include navigation markup in your HTML*

All options below are wrapped in a `navigation` object

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| enabled | boolean | false | to use or not to use |
| next | string | '.bee3D--nav__next' | A unique selector for the **next** trigger. |
| prev | string | '.bee3D--nav__prev' | A unique selector for the **prev** trigger. |

**Navigation Markup:**
Default navigation markup. Must be nested within the Bee3D slider parent.

```html
<article class="bee3D--parent">
    <!-- Slides Markup Here -->

    <!-- Navigation Arrows -->
    <span class="bee3D--nav bee3D--nav__prev"></span>
    <span class="bee3D--nav bee3D--nav__next"></span>
</article>
```


### AJAX

If the slider is to make AJAX requests & dynamically add new slides

All options below are wrapped in a `ajax` object

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| enabled | boolean | false | use ajax calls? |
| path | string | null | URL to query |
| when | integer | 2 | when to make the request? eg: 2nd to last slide |
| maxFetches | integer | null | max # of times to query this path/URL <br>null == infinite fetches
| constructor | function | fn(data){} | function callback to build new slides with data's contents |


### Autoplay

If the slider is to autoplay its slides.

All options below are wrapped in a `autoplay` object

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| enabled | boolean | false | use autoplay? |
| speed | integer | 5000 | autoplay time (ms) per slide |
| pauseHover | boolean | false | pause autoplay on hover ? |


### Loop

If the slider is to loop through its slides, instead of ending on the last one.

All options below are wrapped in a `loop` object

| Option | Type | Default | Description |
| ------ | ---- | ------- | ----------- |
| enabled | boolean | false | loop back to start? |
| continuous | boolean | false | continuous loop effect? |
| offset | integer | 2 | # of slides to offset to make loop seem infinite<br>may be different for each effect |
  sync: {
    enabled: false,
    targets: []
  },
  parallax: {
    // use parallax effect ?
    enabled: false,
    // class name to add
    className: 'bee3D--parallax',
    // data-depth
    friction: 0.7,
    // parallax library settings
    settings: {
      relativeInput: true,
      clipRelativeInput: true,
      calibrateX: true,
      calibrateY: true,
      scalarX: 4.0,
      scalarY: 5.0,
      frictionX: 0.1,
      frictionY: 0.1
    }
  },
  shadows: {
    // cast shadows under slides?
    enabled: false,
    // HTML to add
    template: [
      '<div class="bee3D--shadow-wrapper">',
        '<div class="bee3D--shadow">',
          '<span></span>',
        '</div>',
      '</div>'
    ].join('')
  },
  // callbacks
  onInit: function() {},
  onChange: function() {},
  onDestroy: function() {}