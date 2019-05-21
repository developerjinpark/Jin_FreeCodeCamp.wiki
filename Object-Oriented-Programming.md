# Object Oriented Programming: Define a Constructor Function

Constructors are functions that create new objects. They define properties and behaviors that will belong to the new object. Think of them as a blueprint for the creation of new objects.

Here is an example of a constructor:

```javascript
function Bird() {
  this.name = "Albert";
  this.color = "blue";
  this.numLegs = 2;
}
```

# Object Oriented Programming: Verify an Object's Constructor with `instanceof`

Anytime a constructor function creates a new object, that object is said to be an instance of its constructor. JavaScript gives a convenient way to verify this with the `instanceof` operator. `instanceof` allows you to compare an object to a constructor, returning true or false based on whether or not that object was created with the constructor. 

Here's an example:

```javascript
let Bird = function(name, color) {
  this.name = name;
  this.color = color;
  this.numLegs = 2;
}

let crow = new Bird("Alexis", "black");

crow instanceof Bird; // => true
```

If an object is created without using a constructor, `instanceof` will verify that it is not an instance of that constructor:

```javascript
let canary = {
  name: "Mildred",
  color: "Yellow",
  numLegs: 2
};

canary instanceof Bird; // => false
```

# Object Oriented Programming: Use Prototype Properties to Reduce Duplicate Code

Since `numLegs` will probably have the same value for all instances of Bird, you essentially have a duplicated variable `numLegs` inside each `Birdinstance`.

This may not be an issue when there are only two instances, but imagine if there are millions of instances. That would be a lot of duplicated variables.

A better way is to use Bird’s `prototype`. The `prototype` is an object that is shared among ALL instances of Bird. Here's how to add `numLegs` to the Bird `prototype`:

```javascript
function Bird(name, color) {
  this.name = name;
  this.color = color;
};

Bird.protopyt.numLegs = 2;  // Changing the prototype to a new object
// Now all instances of Bird have the numLegs property.

console.log(duck.numLegs);   // prints 2
console.log(canary.numLegs); // prints 2
```

Since all instances automatically have the properties on the prototype, think of a prototype as a "recipe" for creating objects.

Note that the prototype for duck and canary is part of the Bird constructor as Bird.prototype. Nearly every object in JavaScript has a prototype property which is part of the constructor function that created it.

```javascript
console.log(duck.hasOwnProperty(‘name’));               // true
console.log(duck.hasOwnProperty(‘numLegs’));            // false
console.log(duck.hasOwnProperty(‘prototype’));          // false
console.log(Bird.hasOwnProperty(‘numLegs’));            // false
console.log(Bird.hasOwnProperty(‘prototype’));          // true
console.log(Bird.prototype.hasOwnProperty(‘numLegs’));  // true
```

# Object Oriented Programming: Understand the Constructor Property

There is a special constructor property located on the object instance duck that was created in the previous challenges:

```javascript
let duck = new Bird();
console.log(duck.constructor === Bird); //prints true
```

Note that the constructor property is a reference to the constructor function that created the instance.

**Note: **
Since the constructor property can be overwritten it’s generally better to use the `instanceof` method to check the type of an object.

# Object Oriented Programming: Remember to Set the Constructor Property when Changing the Prototype

There is one crucial side effect of manually setting the prototype to a new object. It erased the constructor property! The code in the previous challenge would print the following for duck:

```javascript
console.log(duck.constructor)
// prints ‘undefined’ - Oops!
```

To fix this, whenever a prototype is manually set to a new object, remember to define the constructor property:

```javascript
Bird.prototype = {
  constructor: Bird, // define the constructor property
  numLegs: 2,
  eat: function() {
    console.log("nom nom nom");
  },
  describe: function() {
    console.log("My name is " + this.name); 
  }
};
```

# Object Oriented Programming: Set the Child's Prototype to an Instance of the Parent

In the previous challenge you saw the first step for inheriting behavior from the supertype (or parent) Animal: making a new instance of Animal.

This challenge covers the next step: set the prototype of the subtype (or child)—in this case, Bird—to be an instance of Animal.

```javascript
Bird.prototype = Object.create(Animal.prototype);
```

Remember that the prototype is like the "recipe" for creating an object. In a way, the recipe for Bird now includes all the key "ingredients" from Animal

# Object Oriented Programming: Reset an Inherited Constructor Property

When an object inherits its prototype from another object, it also inherits the supertype's constructor property.

Here's an example:

```javascript
function Bird() { }
Bird.prototype = Object.create(Animal.prototype);
let duck = new Bird();
duck.constructor // function Animal(){...}
```

But duck and all instances of Bird should show that they were constructed by Bird and not Animal. To do so, you can manually set Bird's constructor property to the Bird object:

```javascript
Bird.prototype.constructor = Bird;
duck.constructor // function Bird(){...}
```

# Object Oriented Programming: Add Methods After Inheritance and Override Inherited Methods

A constructor function that inherits its prototype object from a supertype constructor function can still have its own methods in addition to inherited methods.

For example, Bird is a constructor that inherits its prototype from Animal:

```javascript
function Animal() { }
Animal.prototype.eat = function() {
  console.log("nom nom nom");
};
function Bird() { }
Bird.prototype = Object.create(Animal.prototype);
Bird.prototype.constructor = Bird;
```

In addition to what is inherited from Animal, you want to add behavior that is unique to Bird objects. Here, Bird will get a fly() function. Functions are added to Bird'sprototype the same way as any constructor function:

```javascript
Bird.prototype.fly = function() {
  console.log("I'm flying!");
};
```

Now instances of Bird will have both `eat()` and `fly()` methods:

```javascript
let duck = new Bird();
duck.eat(); // prints "nom nom nom"
duck.fly(); // prints "I'm flying!"
```

It's possible to override an inherited method. It's done the same way - by adding a method to `ChildObject.prototype` using the same method name as the one to override.

**Note: ** To set the prototype to a new object that already contains the properties is a more efficient way; however, it is not applied to already made objects.

```javascript
function Animal() { }
Animal.prototype.eat = function() { console.log("nom nom nom"); };

function Dog() { }
Dog.prototype = Object.create(Animal.prototype);

let b = new Dog();		// defined b before setting Dog.prototype as an object
console.log(b.constructor);	// return function Animal() {}
Dog.prototype = {
    constructor: Dog,
    speak: function () {
        console.log('Woof!');
    }
};
let c = new Dog();		// defined c after setting Dog.prototype as an object
console.log(b.constructor);	// return function Animal() {}, constructor is not changed
console.log(c.constructor);	// return function Dog() {}
b.speak();			// speak is undefined
c.speak();			// return Woof!

function Bird() { }
Bird.prototype = Object.create(Animal.prototype);

let d = new Bird();		// defined d before setting value of Bird.prototype
console.log(d.constructor);	// return function Animal() {}
Bird.prototype.constructor = Bird;
Bird.prototype.speak = function () {
    console.log('cheep cheep!');
};
let e = new Bird();		// defined e after setting value of Bird.prototype
console.log(d.constructor);	// return function Bird() {}, constructor is changed, so speak 
// function is working
console.log(e.constructor);	// return function Bird() {}
d.speak();			// return cheep cheep!
e.speak();			// return cheep cheep!
```

# Object Oriented Programming: Use a Mixin to Add Common Behavior Between Unrelated Objects

As you have seen, behavior is shared through inheritance. However, there are cases when inheritance is not the best solution. Inheritance does not work well for unrelated objects like Bird and Airplane. They can both fly, but a Bird is not a type of Airplane and vice versa.

For unrelated objects, it's better to use mixins. A mixin allows other objects to use a collection of functions.

```javascript
let flyMixin = function(obj) {
  obj.fly = function() {
    console.log("Flying, wooosh!");
  }
};
```

The flyMixin takes any object and gives it the fly method.

```javascript
let bird = {
  name: "Donald",
  numLegs: 2
};

let plane = {
  model: "777",
  numPassengers: 524
};

flyMixin(bird);
flyMixin(plane);
```

Here bird and plane are passed into flyMixin, which then assigns the fly function to each object. Now bird and plane can both fly:

```javascript
bird.fly(); // prints "Flying, wooosh!"
plane.fly(); // prints "Flying, wooosh!"
```

Note how the mixin allows for the same fly method to be reused by unrelated objects bird and plane.

# Object Oriented Programming: Use Closure to Protect Properties Within an Object from Being Modified Externally

The simplest way to make properties private is by creating a variable within the constructor function. This changes the scope of that variable to be within the constructor function versus available globally. This way, the property can only be accessed and changed by methods also within the constructor function.

```javascript
function Bird() {
  let hatchedEgg = 10; // private property

  this.getHatchedEggCount = function() { // publicly available method that a bird object can use. This is called clouser.
    return hatchedEgg;
  };
}
let ducky = new Bird();
ducky.getHatchedEggCount(); // returns 10
```

# Object Oriented Programming: Understand the Immediately Invoked Function Expression (IIFE)

A common pattern in JavaScript is to execute a function as soon as it is declared:

```javascript
(function () {
  console.log("Chirp, chirp!");
})(); // this is an anonymous function expression that executes right away
// Outputs "Chirp, chirp!" immediately
```

Note that the function has no name and is not stored in a variable. The two parentheses () at the end of the function expression cause it to be immediately executed or invoked. This pattern is known as an immediately invoked function expression or IIFE.

# Object Oriented Programming: Use an IIFE to Create a Module

An immediately invoked function expression(IIFE) is often used to group related functionality into a single object or module. For example, an earlier challenge defined two mixins:

```javascript
function glideMixin(obj) {
  obj.glide = function() {
    console.log("Gliding on the water");
  };
}
function flyMixin(obj) {
  obj.fly = function() {
    console.log("Flying, wooosh!");
  };
}
```

We can group these mixinsinto a module as follows:

```javascript
let motionModule = (function () {
  return {
    glideMixin: function (obj) {
      obj.glide = function() {
        console.log("Gliding on the water");
      };
    },
    flyMixin: function(obj) {
      obj.fly = function() {
        console.log("Flying, wooosh!");
      };
    }
  }
}) (); // The two parentheses cause the function to be immediately invoked
```

**Note** that you have an immediately invoked function expression (IIFE) that returns an object motionModule. This returned object contains all of the mixin behaviors as properties of the object.

The advantage of the module pattern is that all of the motion behaviors can be packaged into a single object that can then be used by other parts of your code. Here is an example using it:

```javascript
motionModule.glideMixin(duck);
duck.glide();
```