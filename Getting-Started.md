### Dependencies

* [Classie](https://github.com/desandro/classie): Ensures that classes are added, toggled, and removed correctly on every browser, including the dreadful Internet Explorer.
* [Parallax](http://matthew.wagerfield.com/parallax/): **(optional)** Reads mouse, swipe, or tilt interactions and converts those actions into movement "interactions". More information on using Parallax inside Bee3D can be found [here](https://github.com/lukeed/bee3d/wiki/Feature:-Parallax).

### Setup

```html
<html>
<head>
    <link href="styles/bee3D.min.css" rel="stylesheet">
</head>
<body>
    <!-- At bottom of page -->
    <script src="scripts/dependencies/classie.js"></script>
    <script src="scripts/bee3D.min.js"></script>
</body>
</html>
```

### Basic Markup

Bee3D must have HTML markup ready before it is initialized. It will use these elements to construct and manage the slides.

You may use whichever HTML tags you'd like; however, the following is a good start:

```html
<div id="demo" class="bee3D--parent">
  <section class="bee3D--slide">Slide 1</section>
  <section class="bee3D--slide">Slide 2</section>
  <section class="bee3D--slide">Slide 3</section>
</div>
```

### Basic Javascript

Generally, you want to assign each Bee3D slider to a variable so that you may interact with it later.

Here, we are assigning a slider to a variable named `slider`:

```javascript
var demo = document.getElementById('demo');

var slider = new Bee3D(demo, {
  effect: 'concave',
  // ... more options here
});
```

### Usage

Let's put it all together...

```html
<html>
<head>
    <link href="styles/bee3D.min.css" rel="stylesheet">
</head>
<body>
 
  <!-- Your Page Content... -->
 
  <!-- Bee3D Slider Markup -->
  <div id="demo" class="bee3D--parent">
    <section class="bee3D--slide">Slide 1</section>
    <section class="bee3D--slide">Slide 2</section>
    <section class="bee3D--slide">Slide 3</section>
  </div>
	
<!-- At bottom of page -->
<script src="scripts/dependencies/classie.js"></script>
<script src="scripts/bee3D.min.js"></script>
 
<!-- Now we create a new slider -->
<script>
  var demo = document.getElementById('demo');

  var slider = new Bee3D(demo, {
    effect: 'concave',
    // ... more options here
  });
</script>
</body>
</html>
```