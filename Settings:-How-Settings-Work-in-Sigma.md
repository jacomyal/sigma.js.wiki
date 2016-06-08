## How Settings Work in Sigma

Sigma is a very complex library, made of several different interconnected components. And customizing sigma in nice ways often requires to change how some of these components work by changing their configuration. And this requires a pretty precise way to deal with settings.

Here is a basic example to understand the problem:

 1. It must be possible to have two running instances of sigma with different parameters.
 2. It must be possible to have two running renderers of the same sigma instance with different parameters.
 3. The settings of each renderer, of each instance, and the global settings must be modifiable at any time.

So, anytime a component of a sigma's instance must retrieve a settings value, it will first be checked in its own configuration, then in the instance one, and finally in the global default settings.

Let's introduce the class that deals with this problem in sigma, **`sigma.classes.configurable`**. Basically, here is how it works:

 1. It is a function that must be instantiated with some objects.
 2. It can retrieve, for a given key, a value from an object.
 3. If multiple objects are given, the function will return the first value found in an object where the key is.
 4. It is also possible to call it with more objects that will checked at first.
 5. It is finally possible to embed more objects in it with its method `embedObjects`.

And all the objects to search in can be dynamically changed, so this function never clones any object and just keeps reference to them.

Here are some examples to make it simpler to understand:

#### Instantiation
```javascript
var settings = new sigma.classes.configurable({
  param1: 'abc',
  param2: 42
});
```

#### Retrieve a value
```javascript
console.log(settings('param1')); // outputs 'abc'
console.log(settings('param2')); // outputs 42
console.log(settings('param3')); // outputs undefined
```

#### Retrieve a value through other objects
```javascript
console.log(settings({ param2: 'def' }, 'param1')); // outputs 'abc'
console.log(settings({ param2: 'def' }, 'param2')); // outputs 'def'
console.log(settings({ param2: 'def' }, 'param3')); // outputs undefined
```

#### Embed other objects
```javascript
var embed = settings.embedObjects({ param2: 'def' });
console.log(embed('param1')); // outputs 'abc'
console.log(embed('param2')); // outputs 'def'
console.log(embed('param3')); // outputs undefined
```

It is also noticeable that the function returned by the `embedObjects` is a new configurable `instance`, which provides as well the possibility to pass objects before the key, and the `embedObjects` method. You can check the sourcecode to know more about it.

#### Instantiation
```javascript
var multiSettings = new sigma.classes.configurable(
  {
    param1: 'abc',
    param2: 42
  },
  {
    param2: 123,
    param3: 456,
  }
);

console.log(multiSettings('param1')); // outputs 'abc'
console.log(multiSettings('param2')); // outputs 123
console.log(multiSettings('param3')); // outputs 456
console.log(multiSettings('param4')); // outputs undefined
```