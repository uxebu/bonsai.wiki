Bonsai provides a generic `Animation` class which allows you to animate in a variety of ways.

First we'll cover the `DisplayObject#animate` method though, because that's what you'll usually use:

## DisplayObject#animate

```js
var redSquare = Shape.rect(0, 0, 100, 100).attr('fillColor', 'red');
redSquare.addTo(stage);
redSquare.animate('1s', {
  x: 200,
  y: 200
});
```

The above code will animate our red square to `{200,200}` on the stage over a duration of one second. 

The animate method takes three arguments:

```js
animate(duration, properties[, options])
```

Duration can be set in a number of ways:

 * `__s` (seconds)
 * `__ms` (millseconds)
 * `__%` (percent of stage frame length)

The percentage unit will only work correctly if you've explicitly set the length of the entire movie.

The second argument, properties, is simply a map of all properties you want to animate with their end-values, i.e. the values you want to animate *to*:

```js
// Animate to a position of {0,20} and scale horizontally by a factor of two.
myDisplayObject.animate('1s', {
  x: 0,
  y: 20,
  scaleX: 2
});
```


