## Event Commands

There are also some event commands that are built in to Bee3D sliders. 

| Action Name  | Description |
| ------------- | ------------- |
| **next** | Go to next slide. |
| **prev** | Go to previous slide. |
| **slide** | Get or Set the active slide index. |

**Example Usage**

```javascript
// Go to next slide
slider.el.next();

// Go to previous slide
slider.el.prev();

// Go to a specific slide
slider.el.slide(2); // activate third slide

// Get the active slide's index
slider.el.slide(); // 0
```

#### Command Listeners

There are additional event listeners that are available for you to use. However, 99% of the time you are better off using the generic [`.on('activate')`](https://github.com/lukeed/bee3d/wiki/Events#event-listeners) listener.

| Event Name | Description |
| -------- | -------- |
| **next** | The **next** slide was activated. |
| **prev** | The **previous** slide was activated. |
| **slide** | A **specific** slide was requested, by its index position. |

**Example Usage**

```javascript
slider.el.on('next', function(event) {
  // the next slide was activated
  console.log('This is the activated slide: ', event.slide);
  console.log('This is the activated index: ', event.index);
});

slider.el.on('slide', function(event) {
  // a specific slide was activated..
  console.log('This is the activated slide: ', event.slide);
  console.log('This is the activated index: ', event.index);
});
```

### Custom Event Data

You may pass in optional event data using these [event commands](https://github.com/lukeed/bee3d/wiki/Events-Commands#event-commands). These commands may be passed optional event objects that are merged with the `event` object that the [event listeners](https://github.com/lukeed/bee3d/wiki/Events-Commands#command-listeners) will interpret.

**Example Usage**

```javascript
// Trigger 'next' command
slider.el.next({
  foo: 'bar'
});

// Listener for 'next' command
slider.el.on('next', function(event){
  event.index;
  event.slide;
  // custom data
  event.foo; // 'bar'
});
```