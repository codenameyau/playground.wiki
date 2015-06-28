## Custom Animation
Here's how to override the default animation, which updates orbit controls and the renderer. You'll likely want to override the animation if you're using a shader composer for rendering.

```javascript
var playground = new Playground();

playground.setAnimation(function() {
  // Add custom animations here.

  // Default animation.
  playground.defaultAnimation();
});
```

--

Here's how to specify each individual animation component.

```javascript
var playground = new Playground();

playground.setAnimation(function() {
  // Add custom animations here.

  // Default animation.
  playground.controls.update();
  playground.renderScene();
});
```