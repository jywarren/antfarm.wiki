Welcome to the antfarm wiki!

There are lots of commands you can use to give the ants behaviors. Also please post interesting ones you've come up with in the Examples section below.

Also, please feel free to suggest new properties and commands, and/or submit them via pull requests!

****

See [these examples](https://github.com/jywarren/antfarm/wiki/Scripts)

****

##Commands & Properties

###Ant

`this.x`, `this.y` - most basic x,y location

`this.color` - get or set color using CSS colors, such as `"red"`, `"#ff0066"`, `"#bbc"`, or `"rgba(255,255,255,0.5)"`

`this.width`, `this.height` - dimensions in pixels

`this.direction` - the direction the ant is going, out of 360 degrees. 

`this.speed` - how far the ant travels, in pixels, each cycle. Be careful, they can escape if speeds are too high!

###Field

`field.red(x,y)`, `field.green(x,y)`, `field.blue(x,y)` - get color of given x,y position

`field.darkenRed(x,y,amount)`, `field.darkenGreen(x,y,amount)`, `field.darkenBlue(x,y,amount)` - darken one color of x,y position

`field.color(x,y,color,value)` - get or set `color` using "red", "green", "blue", or "alpha". Omit `value` to get.

****

##Examples

````js
// change color when you bump a wall
onBump: function () {

  this.direction += 90;
  this.color = "blue;

}
````