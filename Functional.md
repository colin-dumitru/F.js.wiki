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

**Examples**

<pre>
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
</pre>