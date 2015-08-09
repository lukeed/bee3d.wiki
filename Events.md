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