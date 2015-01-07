## Basic usage

Before using any helper methods, a collection must be converted to the internal *F.Iterable* collection type. By doing this, you enable method chaining on collections and lazy-evaluation for some operations.

**Usage**
<pre>
F(&lt;collection&gt;)
</pre>

Where &lt;collection&gt; can be one of these types:
* Plan JavaScript array
* ES6 generators
* HTMLCollections
* Any indexable collection which has a *length* property
* Plain JavaScript objects (values will be key-value pairs)
* Unary functions which generate values. Return undefined when the chain should be stopped.

Calling this method will return a *F.Iterable* instance, which can be used for chaining methods described below.

**Examples**

```JavaScript
// Works on plain JavaScript arrays
F([1,2,3,4]).toArray();

// Typed arrays
F(new Int32Array(5)).toArray();

// ES6 generators
function *gen() {
	yield 1;
	yield 2;
	yield 3;
}
F(gen()).toArray();

// HTML Collections
F(document.getElementsByTagName("a")).toArray()

// Objects
F({name: "Dover", surname: "Colin"}).values().toArray()

// Functions and ES6 Arrow Functions
F(index => index < 5 ? 2 * index : undefined).toArray()
```

## Iterable.toArray()
`eager`

Collects all elements from an Iterable into a JavaScript array object.

**Usage**
<pre>
F(...).toArray()
</pre>

* **return** - a plain JavaScript array which contains all elements from the calling iterable.
  
**Examples**

```JavaScript
F([1, 2, 3]).toArray();
// Output is [1, 2, 3]

function *gen() {
	yield 1;
	yield 2;
	yield 3;
}
F(gen()).toArray();
// Output is [1, 2, 3]
```

## Iterable.toMap()
`eager`

Converts a list of pairs to a map (regular JavaScript object) where the key is the first element of the pair and the value is the second element of the pair.

**Usage**
<pre>
F(...).toMap()
</pre>

* **return** - the list of pairs converted to a plain object.
  
**Examples**

```JavaScript
F([["A", 1], ["B", 2]]).toMap();
// Output is {A:1, B:2}
```

## Iterable.concat()
`lazy`

Concatenates two or more *F.Iterable* instances into a single *F.Iterable* instance.

**Usage**
<pre>
F(...).concat(&lt;iterable&gt;...)
</pre>

* **iterables** - a single instance of *F.Iterable* o be concatenated to the original iterable. An unlimited number of iterables can be passes as parameters. If the object is not an instance of *F.Iterable*, then it will be converted automatically (as long as it's an instance of one of the supported types).
* **return** - a new lazy instance of *F.Iterable* with the elements from all input iterables concatenated.
  
**Examples**

```JavaScript
F([1, 2, 3]).concat([4,5]).concat(F([6,7,8]), [9, 10]).toArray();
// Output is [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

```

## Iterable.map()
`lazy`

Converts all elements of an input iterable by applying an input unary function.

**Usage**
<pre>
F(...).map(&lt;unary function&gt;)
</pre>

* **unary function** - input function which will be applied on all elements of the calling iterable
* **return** - a new lazy instance of *F.Iterable* with the elements transformed
  
**Examples**

```JavaScript
F([1, 2, 3]).map(function(x) {
	return x * 2;
}).toArray();
// Output is [2, 4, 6]

F(["John", "Mike", "Colin"]).map(x => x.length).toArray();
// Output is [4, 4, 5]
```

## Iterable.filter()
`lazy`

Drops all elements from the input iterable which do not pass the given predicate.

**Usage**
<pre>
F(...).filter(&lt;predicate&gt;)
</pre>

* **predicate** - input predicate which is applied on all elements of the input iterable.
* **return** - a new lazy instance of *F.Iterable* with the elements filtered.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(function(x) {
	return x % 2 == 0;
}).toArray();
// Output is [2, 4]

F(["John", "Mike", "Colin"]).filter(x => x.length == 5).toArray();
// Output is ["Colin"]
```

## Iterable.zip()
`lazy`

Aggregates two separate iterables, into a single iterable of pairs. It puts the first elements of both input arrays input a single output pair, the second elements of both input arrays into another pair, and so on.

**Usage**
<pre>
F(...).zip(&lt;iterable&gt;)
</pre>

* **iterable** - a second iterable instance from which the second element of all pairs will be extracted.
* **return** - an iterable of pairs
  
**Examples**

```JavaScript
F(["John", "Mike", "Colin"]).zip([1, 2, 3]).toArray()
// Output is [["John",1],["Mike",2],["Colin",3]]

F(["Red", "Blue", "Green"]).zip(F(["#F00", "#0F0", "#00F"])).toArray()
// Output is [["Red","#F00"],["Blue","#0F0"],["Green","#00F"]]

```

## Iterable.flatten()
`lazy`

Converts an iterable of iterables into a single iterable containing all elements one level deep from the original iterable.

**Usage**
<pre>
F(...).flatten()
</pre>

* **return** - a single iterable will all the one-level-deep elements from the original iterable concatenated
  
**Examples**

```JavaScript
F([[1, 2, 3], ["John"], [4, 5]]).flatten().toArray()
// [1,2,3,"John",4,5]

F([
	F(["Also"]), ["Works", "on"], F(["Iterables"])
]).flatten().toArray()
// Output is ["Also","Works","on","Iterables"]
```

## Iterable.partition()
`eager`

Splits an input iterable using a boolean function, which is applied on each member of the original iterable. If the method returns true, then the element is put into the first array, otherwise it is put into the second array.

**Usage**
<pre>
F(...).partition(&lt;predicate&gt;)
</pre>

* **predicate** - input predicate used to split elements into two seprate groups
* **return** - a pair of arrays, where the first arrays contains elements which satisfy the predicate, and the second array element which fail the predicate.
  
**Examples**

```JavaScript
F(["John", "Mike", 1, 2, "Colin", 3]).partition(x => x.length)
// Output is [["John","Mike","Colin"],[1,2,3]]
```

## Iterable.find()
`eager`

Finds the first element which matches the given predicate.

**Usage**
<pre>
F(...).find(&lt;predicate&gt;)
</pre>

* **predicate** - input predicate used to match element.
* **return** - the first element which matches the given predicate, or *undefined* if no elements are valid.
  
**Examples**

```JavaScript
F(["John", "Mike", "Colin"]).find(x => x.length == 5)
// Output is "Colin"

F([1, 3, 5]).find(x => x % 2 == 0)
// Output is undefined
```

## Iterable.findIndex()
`eager`

Returns the index of the first element which matches the given predicate.

**Usage**
<pre>
F(...).findIndex(&lt;predicate&gt;)
</pre>

* **predicate** - input predicate used to match elements.
* **return** - the index of first element which matches the given predicate, or *-1* if no elements are valid.
  
**Examples**

```JavaScript
F(["John", "Mike", "Colin"]).findIndex(x => x.length == 5)
// Output is 2

F([1, 3, 5]).findIndex(x => x % 2 == 0)
// Output is -1
```

## Iterable.drop()
`lazy`

Drops a fixed number of elements from the beginning of the iterable.

**Usage**
<pre>
F(...).drop(&lt;count&gt;)
</pre>

* **count** - the number of elements to drop. If the count is greater than the number of elements the iterable contains, then an empty iterable is returned.
* **return** - a new lazy iterable instance, without the first &lt;count&gt; elements.
  
**Examples**

```JavaScript
F([1, 2, 3, 4, 5]).drop(2).toArray()
// Output is [3, 4, 5]
```

## Iterable.take()
`lazy`

Takes only the first &lt;count&gt; non-filtered elements from the iterable chain. The chain will be stopped (including the input stream)
when the limit is reached. 

**Usage**
<pre>
F(...).take(&lt;count&gt;)
</pre>

* **count** - the number of values to take.
* **return** - a new iterable instance.
  
**Examples**

```JavaScript
F(F.eventStream(document, "keydown"))
	.property("keyCode")
	.log()
	.take(5)
	.pullStream(F.lastStream)
```

## Iterable.dropWhile()
`lazy`

Drops elements from the beginning of an iterable until the given predicate is no longer satisfied.

**Usage**
<pre>
F(...).dropWhile(&lt;predicate&gt;)
</pre>

* **predicate** - the predicate used to match elements.
* **return** - a new lazy iterable instance, without the first elements which match the given predicate.
  
**Examples**

```JavaScript
F([2, 4, 1, 4, 5]).dropWhile(x => x % 2 == 0).toArray()
// Output is [1, 4, 5]

F(["John", "Mike", "Colin"]).dropWhile(x => x.length < 10).toArray()
// Output is []
```

## Iterable.takeWhile()
`lazy`

Takes elements from the beginning of an iterable until the given predicate is no longer satisfied.

**Usage**
<pre>
F(...).takeWhile(&lt;predicate&gt;)
</pre>

* **predicate** - the predicate used to match elements.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([2, 4, 1, 4, 5]).takeWhile(x => x % 2 == 0).toArray()
// Output is [2, 4]
```

## Iterable.fold()
`eager`

Reduces an entire iterrable to a single value, by continuously applying a binary function on all elements. 

This method takes two forms, depending on the number of parameters which are passed. If only a single parameter is given (the reduce function), then this method first applies the binary function on the first two elements of the iterable, and the resulting value is then passed as the “right” parameter to subsequent calls.

If a second argument is given (the starting value) then the first binary call is made with the first element of the iterable and the second argument to the “reduce” function.

**Usage**
<pre>
F(...).fold(&lt;function&gt; [, &lt;starting value&gt;])
</pre>

* **function** - the binary reduce function.
* **starting value** - starting value for the reduce operation. Can be omitted.
* **return** - the final return value of the reduce function.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).fold((x, y) => x + y)
// Output is 10

F(["John", "Mike", "Colin"]).fold((x, y) => x + " " + y, "My brothers are:")
// Output is "My brothers are: John Mike Colin"
```

## Iterable.foreach()
`eager`

Applies the given callback on all elements of the input iterable.

**Usage**
<pre>
F(...).foreach(&lt;callback&gt;)
</pre>

* **callback** - the unary function which will be called for every element of the iterable. The first argument is the current element, the second argument is the elements index into the iterable, and the third argument is a boolean flag which signals if there are no more elements to iterate over.
* **return** - undefined
  
**Examples**

```JavaScript
var sum = 0,
	count = 0;

F([1, 2, 3, 4]).foreach(function(elem) {
	sum += elem;
	count++;
})
console.log(sum / count);
// Output is 2.5
```

## Iterable.each()
`lazy`

Applies the given callback on all elements of the input iterable. Unlike `foreach`, this method evaluates lazily. This means you can chain multiple `each` invocations, and that it works on streams. 

The same input value is passed along the chain.

**Usage**
<pre>
F(...).each(&lt;callback&gt;)
</pre>

* **callback** - the unary function which will be called for every element of the iterable. 
* **return** - a new chainable iterable.
  
**Examples**

```JavaScript
var sum = 0,
	count = 0;

F([1, 2, 3, 4])
	.each(function(elem) {
		sum += elem;
		return "Whatever you want";
	})
	.each(function(elem) {
		count++;
	})
	.toArray();
	
console.log(sum / count);
// Output is 2.5
```

## Iterable.reverse()
`eager`

Reverses the elements of an iterable. The resulting value is still an iterable.

**Usage**
<pre>
F(...).reverse()
</pre>

* **return** - a new iterable instance with the elements from the original iterable in reverse order.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).reverse().toArray();
// Output is 2.5
```

## F.log()
`lazy`

Logs all input values to the console.

**Usage**
<pre>
F(...).log()
</pre>

* **return** - a new stream instance.
  
**Examples**

```JavaScript
F([1, 2, 3, 4])
	.filter(function(x) {
		return x % 2 == 0;
	})
	.log()
	.fold(function(l, r) {
		return l + r;
	});

// Output is 4, 8
```

## Iterable.keys()
`lazy`

Maps a pair to the first value in the pair. 

**Usage**
<pre>
F(...).keys()
</pre>

* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F({
	"name": "Dumitru",
	"surname": "Colin"
}).keys().toArray()
// Output is ["name", "surname"]
```

## Iterable.values()
`lazy`

Maps a pair to the second value in the pair.

**Usage**
<pre>
F(...).values()
</pre>

* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F({
	"name": "Dumitru",
	"surname": "Colin"
}).values().toArray()
// Output is ["Dumitru", "Colin"]
```

## Iterable.property()
`lazy`

Naps an input value to a nested property. The method is variadic, and you can give multiple properties as varargs.

**Usage**
<pre>
F(...).property(&lt;property name&gt;...)
</pre>

* **property name** * - the name of the propertie(s) to drill down into. Can be repeated for nested properties.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([
	{"name": "Colin"},
	{"name": "Dave"},
	{"name": "Jake"}
]).property("name", "length").toArray()
// Output is [5, 4, 4]
```

## Iterable.unique()
`lazy`

Filters elements which are not unqiue (were previously pushed through the iterable chain).

**Usage**
<pre>
F(...).unique();
</pre>

* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([1, 2, 3, 1, 1, 4, 5, 2])
      .unique()
      .toArray()
// Output is [1, 2, 3, 4, 5]
```

## Iterable.all()
`eager`

Evaluates a predicate on all elements of the iterable chain, and returns true if ALL elements evaluate to true. The predicate will evaluate until the first non-matching value. An empty iterable evaluates to true.

**Usage**
<pre>
F(...).all(&lt;predicate&gt;);
</pre>

* **predicate** - the predicate used to check all values of the iterable chain.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([1, 3, 5])
	.all(function(val) {
		return val % 2 == 1;
	});
// Output is true

F([1, 2, 3, 5])
	.all(function(val) {
		return val % 2 == 1;
	});
// Output is false
```

## Iterable.some()
`eager`

Evaluates a predicate on all elements of the chain, and returns true if ANY elements evaluate to true.  An empty iterable evaluates to false.

**Usage**
<pre>
F(...).all(&lt;pred&gt;);
</pre>

* **pred** - the predicate used to check all values of the iterable chain.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([1, 2, 5])
	.some(function(val) {
		return val % 2 == 0;
	});
// Output is true

F([1, 3, 5])
	.all(function(val) {
		return val % 2 == 0;
	});
// Output is false
```

## Iterable.none()
`eager`

Evaluates a predicate on all elements of the chain, and returns true if NO elements evaluate to true.  An empty iterable evaluates to true.

**Usage**
<pre>
F(...).none(&lt;pred&gt;);
</pre>

* **pred** - the predicate used to check all values of the iterable chain.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F([1, 3, 5])
	.none(function(val) {
		return val % 2 == 0;
	});
// Output is true

F([1, 2, 5])
	.all(function(val) {
		return val % 2 == 0;
	});
// Output is false
```

## Iterable.min()
`eager`

Returns the minimum value from an iterable.

**Usage**
<pre>
F(...).min([&lt;less than function&gt;]);
</pre>

* **less than function** - (optional) binary function which return true if the first argument is less than the second argument.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F(["John", "Colin", "Michael"])
	.min(function(l, r) {
		return l.length < r.length;
	})
// Output is "John"
```

## Iterable.max()
`eager`

Returns the maximum value from an iterable.

**Usage**
<pre>
F(...).max([&lt;greater than function&gt;]);
</pre>

* **greater than function** - (optional) binary function which return true if the first argument is greater than the second argument.
* **return** - a new lazy iterable instance.
  
**Examples**

```JavaScript
F(["John", "Colin", "Michael"])
	.max(function(l, r) {
		return l.length > r.length;
	})
// Output is "Michael"
```