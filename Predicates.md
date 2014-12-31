Predicates are nothing more than unary functions which return a boolean value. The helper methods inside the global `P` object were created to compose or alter the functionality of these predicates. They can either be static predicates (which can be used as-is) or they create new instances based on the input parameter. 

## P.and()
`creates new predicate`

Returns a new compound predicate which evaluates to true IFF *all* input predicates evaluate to true for the same arguments.

**Usage**
<pre>
P.and(&lt;predicate;gt;...)
</pre>

* **predicate** - an unary predicate. Parameter can be repeated as many times as needed.
* **return** - a new compound predicate which evaluates to true if all input predicates evaluate to true.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(
	P.and(
		x => x % 2 == 0,
		x => x > 2
	)
).toArray();
// Output is [4]
```

## P.or()
`creates new predicate`

Returns a new compound predicate which evaluates to true IFF *any* input predicates evaluate to true for the same arguments.

**Usage**
<pre>
P.or(&lt;predicate;gt;...)
</pre>

* **predicate** - an unary predicate. Parameter can be repeated as many times as needed.
* **return** - a new compound predicate which evaluates to true if *any* input predicates evaluate to true.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(
	P.or(
		x => x % 2 == 0,
		x => x > 2
	)
).toArray();
// Output is [2, 3, 4]
```

## P.not()
`creates new predicate`

Returns a new predicate which negates the input predicate.

**Usage**
<pre>
P.not(&lt;predicate;gt;)
</pre>

* **predicate** - an unary predicate which will be negated.
* **return** - a new predicate which negates the input predicate.
  
**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(
	P.not(
		x => x % 2 == 0
	)
).toArray();
// Output is [1, 3]
```

## P.alwaysTrue
`static`

Static predicate which always evaluates to true.

**Usage**
<pre>
P.alwaysTrue
</pre>

**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(
	P.alwaysTrue
).toArray();
// Output is [1, 2, 3, 4]
```

## P.alwaysFalse
`static`

Static predicate which always evaluates to false.

**Usage**
<pre>
P.alwaysFalse
</pre>

**Examples**

```JavaScript
F([1, 2, 3, 4]).filter(
	P.alwaysFalse
).toArray();
// Output is []
```

## P.isNull
`static`

Static predicate which evaluates to true IFF the input parameter is `null` or `undefined`. 

*Note:* the weak equality operator is used (`==`).

**Usage**
<pre>
P.isNull
</pre>

**Examples**

```JavaScript
F([1, 2, null, 3, 4]).filter(
	P.isNull
).toArray();
// Output is [ null ]
```

## P.notNull
`static`

Static predicate which evaluates to true IFF the input parameter is *not* `null` or `undefined`. 

*Note:* the weak unquality operator is used (`!=`).

**Usage**
<pre>
P.notNull
</pre>

**Examples**

```JavaScript
F([1, 2, null, 3, 4]).filter(
	P.notNull
).toArray();
// Output is [1, 2, 3, 4]
```

## P.hasProperty()
`creates new predicate`

Creates a new predicate which evaluates to true if the input object has the given property. Nested properties can be passes as VARARGS.

**Usage**
<pre>
P.hasProperty(&lt;property name&gt;...)
</pre>

* **property names** - a string representing the property name to check. If multiple strings are passed, then the predicate will drill-down one level for each property.

**Examples**

```JavaScript
P.hasProperty("parent", "child")({
	parent: {
		child: 1
	}
})
// Output is true

P.hasProperty("parent", "child")({
	parent: {
		uncle: 1
	}
})
// Output is false
```

## P.in()
`creates new predicate`

Creates a new predicate which evaluates to true if the evaluated object is inside the input array.

*Note*: the input list given to the `in()` method must be converted to an array. The `indexOf` method on the input array is used to verify if the evaluated object is contained.

**Usage**
<pre>
P.in(&lt;array&gt;)
</pre>

* **array** - the input array used to verify if an object is include inside.
* **return** - a new predicate instance.

**Examples**

```JavaScript
F([1, 2, 1, 4])
	.filter(P.in([1, 4]))
	.toArray()
// Output is [1, 1, 4]

P.hasProperty("parent", "child")({
	parent: {
		uncle: 1
	}
})
// Output is false
```

## P.equalTo()
`creates new predicate`

Creates a new predicate which evaluates to true if both the input object and the evaluated object are equal (weak equals)

**Usage**
<pre>
P.equalTo(&lt;object to check&gt;)
</pre>

* **object to check** - object to check against for equality.
* **return** - a new predicate instance.

**Examples**

```JavaScript
F([1, true, "1", false])
	.filter(P.equalTo(1))
	.toArray()
// Output is [1, true, "1"]
```

## P.strongEqualTo()
`creates new predicate`

Creates a new predicate which evaluates to true if both the input object and the evaluated object are equal (strong equals).

**Usage**
<pre>
P.strongEqualTo(&lt;object to check&gt;)
</pre>

* **object to check** - object to check against for equality.
* **return** - a new predicate instance.

**Examples**

```JavaScript
F([1, true, "1", false])
	.filter(P.strongEqualTo(1))
	.toArray()
// Output is [1]
```

## P.instanceOf()
`creates new predicate`

Creates a new predicate which evaluates to true if the evaluated objects are an instance of the input type.

**Usage**
<pre>
P.instanceOf(&lt;type&gt;)
</pre>

* **type** - the type to check against.
* **return** - a new predicate instance.

**Examples**

```JavaScript
var p = function(name) {
      this.name = name;
    }

F([new p("John"), 1, 2, new p("Colin"), 3])
      .filter(P.instanceOf(p))
      .toArray()
// Output is { name: "John" }, { name: "Colin" }
```

## P.on()
`cretes new predicate`

Evaluates a predicate on a nested-property of each evaluated objects.

**Usage**
<pre>
P.on(&lt;property&gt;..., &lt;pred&gt;)
</pre>

* **property** - a string value representing the property to extract. Can be repeated for nested properties.
* **pred** - the predicate to run against the nested properties.
* **return** - a new predicate instance.

**Examples**

```JavaScript
var people = [{
      name: "John"
    }, {
      name: "Colin"
    }, {
      nickname: "Dave"
    }];

  F(people)
      .filter(P.on("name", "length", P.equalTo(5)))
      .toArray();
// Output is [{name: "Colin"}]
```

## P.count()
`cretes new predicate`

Creates a new predicate which evaluates to true &lt;count&gt; times, after which it will always evaluate to false.

**Usage**
<pre>
P.count(&lt;count;gt&)
</pre>

* **count** - the number of times to evaluate to true.
* **return** - a new predicate instance.

**Examples**

```JavaScript
F([1, 2, 3, 4, 5])
	.filter(P.count(2))
	.toArray()
// Output is [1, 2]
```

## P.limit()
`cretes new predicate`

Creates a new predicate which evaluates to true &lt;count - 1&gt; times, after which it will always evaluate to false.

**Usage**
<pre>
P.limit(&lt;count;gt&)
</pre>

* **count** - the number of times to evaluate to true (minus 1).
* **return** - a new predicate instance.

**Examples**

```JavaScript
F([1, 2, 3, 4, 5])
	.filter(P.limit(2))
	.toArray()
// Output is [1]
```