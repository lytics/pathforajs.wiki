# Color themes, placeholders and images
Users can pick one of 4 default color themes: “default”, “light” and “dark” or “custom” which can be further customized by changing ‘colors’ property of a widget like shown in example below.

```javascript
var w1 = new pathfora.Message({
   layout: 'button',
   position: 'left',
   msg: 'light button',
   id: 'light-widget',
   theme: 'light'
});

var w2 = new pathfora.Message({
   layout: 'button',
   position: 'right',
   msg: 'dark button',
   id: 'dark-widget',
   theme: 'dark'
});

var w3 = new pathfora.Message({
   layout: 'button',
   position: 'top-left',
   msg: 'custom color button',
   id: 'custom-widget',
   theme: 'custom',
   colors: {
       background: "#fff"
   }
});

var w4 = new pathfora.Message({
   layout: 'button',
   position: 'top-right',
   msg: 'default button',
   id: 'default-widget'
});

pathfora.initializeWidgets([w1,w2,w3,w4]);
```

Instead of editing colors from the config object, one can also target css classes for changing it, keeping in mind that “colors” property should be empty in this case (otherwise it would override style property of DOM elements)

Editable elements of widgets:

Form and subscription widgets also have editable placeholders values:
Form:
```javascript
placeholders: {
    name: "Name",
    title: "Title",
    email: "Email",
    message: "Message"
}
```

Email:
```javascript
placeholders: {
    email: "Email"
}
```

All widgets have an option to add an image to the description:
```javascript
...
image: "myimage.jpg",
...
```