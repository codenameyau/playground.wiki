## Keyboard Events

By default playground will map the `r` key to reset the camera and the `space` key to pause the renderer. Additionally all other keyboard shortcuts will be disabled. You can override this behavior with the following:

```javascript
Playground.prototype.keyboardInput = function(event) {
  // Add your custom keyboard events here.
};
```