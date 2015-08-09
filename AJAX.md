## Dynamically Adding Slides

New slides may be appended to the slider dynamically. We use AJAX to request new data and then pass in a custom `constructor` function to create each new slide.

### Usage

An AJAX library is included by default, so you don't need to rely on an external library like jQuery's `$.ajax` function. Because of this, all you need to do is pass in a `path` value where the new data lives. See [here](https://github.com/lukeed/bee3d/wiki/Options#ajax) for more information.

### Example Response

Your query's response may look something like this:

```json
{
  "data": [
    {
      "title": "New Slide #1",
      "content": "This is slide content."
    }, {
      "title": "New Slide #2",
      "content": "This is slide content."
    }, {
      "title": "New Slide #3",
      "content": "This is slide content."
    }, {
      "title": "New Slide #4",
      "content": "This is slide content."
    }, {
      "title": "New Slide #5",
      "content": "This is slide content."
    }
  ]
}
```

### Example Constructor

With the [example response](#example-response) from above, we can create new slides with the following constructor:

```javascript
// ...
ajax: {
  path: 'demo/api/path',
  constructor: function(data){
    var slide = "<h1 class='demo-title'>" + data.title + "</h1>";
    slide += "<p class='demo-summary'>" + data.content + "</p>";
    
    return slide;
  }
}
```

This will create 5 new slides. The first one will look like this:

```html
<section class="bee3D--slide">
    <div class="bee3D--inner">
        <!-- New Data Goes Here -->
        <h1 class="demo-title">New Slide #1</h1>
        <p class="demo-summary">This is content.</p>
    </div>
</section>
```