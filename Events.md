## Event Binding
All events are bound to the slider element (`slider.el`). 

### Event Listeners

Each event is passed an event object containing references to the relevant slide and its index.

```javascript
var slider = new Bee3D(element, {options});

slider.el.on(eventName, function(event) {
  event.slide; // Relevant slide
  event.index; // Index of relevant slide

  // Prevent default functionality (for deck interaction events only)
  return false;
});
```

In most cases, you will only need to use these event names.

| Event Name  | Description |
| ------------- | ------------- |
| **activate** | A slide has been activated. **event.slide** is the activated slide. |
| **deactivate** | A slide has been deactivated. **event.slide** is the deactivated slide. |

**Example Usage**

```javascript
var slider = new Bee3D(element, {options});

slider.el.on('activate', function(event) {
  console.log('This is the activated slide: ', event.slide);
  console.log('This is the activated index: ', event.index);
});
```

### Custom Events

Its a great idea to create your own events based on reusable logic for your slider. For example, you may like to know when your slider is showing the *third* slide or the *last* slide, and fire a custom event when those conditions are met. 

Optionally, you may pass additional event data when firing your custom event. This data will be merged with the basic event data.

**Example Usage**

```javascript
var maxSlides = slider.el.slides.length;

slider.el.on('activate', function(event) {
  if (event.index == 2) {
    // showing the third slide
    slider.el.fire('thirdSlide');
  }

  if (event.index == maxSlides - 1) {
    // showing the last slide, send custom data
    slider.el.fire('lastSlide', {
      message: 'We are on last slide!'
    });
  }
});

// Custom Listeners
slider.el.on('thirdSlide', function(event) {
  // custom logic here
});

slider.el.on('lastSlide', function(event) {
  event.index;
  event.slide;
  // custom data available here
  event.message; // 'We are on last slide!'
});
```