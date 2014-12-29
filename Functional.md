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
```

## Iterable.map 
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
// Output is [2, 4, 6]
F([1, 2, 3]).map(function(x) {
	return x * 2;
}).toArray();

// Output is [4, 4, 5]
F(["John", "Mike", "Colin"]).map(x => x.length).toArray();
```

## Iterable.filter 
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
// Output is [2, 4]
F([1, 2, 3, 4]).filter(function(x) {
	return x % 2 == 0;
}).toArray();

// Output is ["Colin"]
F(["John", "Mike", "Colin"]).filter(x => x.length == 5).toArray();
```