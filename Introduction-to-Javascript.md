### Variables

```js
var a = 2; // This is a comment
```

### Conditions

```js
if (condition) {
	
} else {
	
}
```

### Loops

```
for (var i=0; i<10; i++) {
	
}
```

### Functions

```js
function f() {
	console.log("Hello, world");
};

var f = function(name) {
	console.log("Hello, " + name);
};
```

### Objects

Literal object:

```js
var myCar = {
	loc: 10;
};

myCar.speed = 5; // You can add properties to the object

// Move the car

myCar.loc++;

// What if there's another car?

var yourCar = {
	loc: 5;
};

yourCar.loc++;
```

You have to rewrite the same code for each object! No go! What if we write a function that will create the objects for us?

```js
var Car = function() {
	var obj = {};
	obj.loc = 10;
	return obj;
};

var myCar = Car();
var yourCar = Car();
```

Functionality should be shared across objects, but each project should have its own properties

```js
var Car = function(loc) {
	var obj = {};
	obj.loc = loc;
	obj.move = function() {
		obj.loc++;
	}
	return obj;
};
```

The code above is correct but it means that every newly created Car object will store its own move function in memory. That's a waste since it's the same for everybody! That's not true for properties: every instance of a car has its own specific property values. Let's pool the functionality into a single place in memory rather than duplicate it every time we create a new object with the constructor.

```js
var Car = function(loc) {
	var obj = {};
	obj.loc = loc;
	obj.move = move;
	return obj;
};

var move = function() {
	obj.loc++; // "obj" not in the scope!
};
```

Enter the keyword "this"!

```js
var move = function() {
	this.loc++; // "this" refers to the object "at the left of the dot" at call time
};
```

But what if we have multiple methods? We would have to list all of them in two places! Let's store the methods somewhere and add them to the object being created when we create it.

```js
var Car = function(loc) {
	var obj = {};
	obj.loc = loc;
	for (var f in methods) {
		obj.f = methods[f];
	}
	return obj;
};

var methods = {
	move: function() {
		this.loc++;
	},
	on: function() {

	},
	off: function() {

	}
};
```

Not a good practice to have this storage for methods available in the global scope. We don't want everyone to be able to access those methods! Let's store it in the class function itself! Indeed, in Javascript, functions can also hold properties!

```js
var f = function(name) {
	console.log("Hello, " + name);
};

f.a = "Hello";
```

Therefore:

```js
var Car = function(loc) {
	var obj = {};
	obj.loc = loc;
	for (var f in Car.methods) {
		obj.f = methods[f];
	}
	return obj;
};

Car.methods = {
	move: function() {
		this.loc++;
	},
	on: function() {

	},
	off: function() {

	}
};
```

The for loop seems kind of weird. Do we really need to copy all these pointers to all methods? Delegations!

```js
var a = {someProperty: 2};
var b = Object.create(a);

console.log(b.someProperty);
```

Therefore:

```js
var Car = function(loc) {
	var obj = Object.create(Car.methods);
	obj.loc = loc;
	return obj;
};

Car.methods = {
	move: function() {
		this.loc++;
	},
	on: function() {

	},
	off: function() {

	}
};
```

Since this pattern is so common, Javascript simplified it and has it built in.

Every function in Javascript has a built-in property called "prototype" that will hold the methods in case you turn that function into a class.

```js
var f = function(name) {
	console.log("Hello, " + name);
};

console.log(f.prototype);
```

Therefore:

```js
Car.prototype.move = function() {
	this.loc++;
};

Car.prototype.on = function() {
	
};

Car.prototype.off = function() {
	
};

var Car = function(loc) {
	var obj = Object.create(Car.prototype); // Repetitive
	obj.loc = loc;
	return obj; // Repetitive
};
```

Furthermore, if we use the keyword "new" when creating an instance of car, Javascript will add for you the repetitive lines

```js
var Car = function(loc) {
	this = Object.create(Car.prototype); // Added by Javascript
	this.loc = loc;
	return this; // Added by Javascript
};

var myCar = new Car(4);
```

So now we can write our Car class as follows:

```js
var Car = function(loc) {
	this.loc = loc;
};

Car.prototype.move = function() {
	this.loc++;
};
```