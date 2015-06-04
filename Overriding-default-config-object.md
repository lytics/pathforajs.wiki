# Overriding default config object
For using the same configuration on multiple widgets one can pass default configuration object as third argument to pathfora.initializeWidgets() function. 
This way all specified fields inside passed object will be overriden and widgets will use this settings as default ones.
Full configuration object:

```javascript
var config = {
   className: "pathfora" //all widgets will have this class
   theme: "default",  // light, dark, custom
   colors: {  // only when custom theme is chosen
       background: '#ddd',
       header: "#333"
       text: "#333",
       close: "#999",
       actionText: "#333",
       actionBackground: "#eee",
       cancelText: "#333",
       cancelBackground: "#eee"
   },
   displayConditions: {
       showOnInit: false, // if widget should be shown out immediately
       showDelay: 0, // [s] time after which widget should be displayed. overrides showOnInit,
       hideAfter: 0, // [s] how long widget should be on screen before hiding. 0 = no autohide timeout.
       displayWhenElementVisible: '' // tracks page for element, and displays widget when element
       scrollPercentageToDisplay: 0 // displays widget when user passes this percent value
   },
   message: {
       layout: "modal", // bar, slideout, button, inline
       position: "",
       variant: "a",
       cancelButton: true,
   },
   subscription: {
       layout: "modal", // modal, bar, button, inline
       position: "",
       variant: "a",
       placeholder: "Email"
   },
   form: {
       layout: "modal", // modal, bar, button, inline
       position: "",
       variant: "a",
       nameField: true,
       titleField: false,
       placeholders: {
           name: "Name",
           title: "Title",
           email: "Email",
           message: "Message"
     }
   }
});
```

Example usage:
```javascript
var message1 = new pathfora.Message({
   msg: "Example widget",
   layout: 'modal'
});

var message2 = new pathfora.Message({
   msg: "Example widget",
   layout: 'modal'
});

var lyticsId = 1234;

var config = {
   generic: {
       theme: 'light'
   }
};

window.pathfora.initializeWidgets([message1, message2], lyticsId, config);
// Both message1 and message2 will be using ‘light’ color theme
```