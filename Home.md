# Welcome to the F.js!

At it's core, F.js is just another functional library which works with most JavaScript collection types. So you can transform, filter, reduce, zip and generally manipulate collections. We call these types of objects "Iterables", and they can be created using the `F(...)` method. Just pass any native array-type object:

```JavaScript
F([1,2,3,4])
```

And that's it! Well, it's not that exciting, so let's add some functional calls:
```JavaScript
F([1,2,3,4])
	.filter(function(x) { return x > 1})
	.map(function(x) { return x * 2})
	.fold(function(l, r) { return l + r})
// output is 18
```

!**Note** - one important thing to remember with F.js is that *some* calls are lazily evaluated. This means that a statement like `map` or `filter` will not get evaluated until there's an eager method at the end. That's why you see some functional methods are marked as `lazy` and some with `eager`. 

You can combine an unlimited number of lazy operations, but there can only be a single eager operation in an iterable chain.

Check out the complete list of functional methods at [this wiki page](https://github.com/colin-dumitru/F.js/wiki/Functional).

### Predicates

F.js also provides a way to combine or manipulate predicates (which are nothing more than unary functions that return a boolean value).

You can combine predicates into `and` statements:

```JavaScript
P.and(
	function(x) { return x > 0 },
	function(x) { return x % 2 == 0 }
)
```

`or` statements:

```JavaScript
P.or(
	function(x) { return x.startsWith("http") },
	P.isNull
)
```

Negate them with `P.not`, add a count limit with `P.count` and many other helper functions. 

Check out the full list complete with examples at [this wiki page](https://github.com/colin-dumitru/F.js/wiki/Predicates)

### Streams

Streams are nothing more than promises which can resolve multiple times. You can either push values to a stream (resolve a promise) or pull values from a stream (listen for the "done" status of a promise).

You can create a stream using the `F.stream()` method, and in their most basic form, you can simply push and pull values from a stream.

```JavaScript
var logStream = F.stream();

// Pull values from the stream
logStream.then(function(value) {
	console.log(value)
});

// Push values to the stream
logStream.push(1);
logStream.push(2);
logStream.push(3);
```

But the real power of streams comes with the fact that they also implement the "Iterable" interface. Meaning they can be used like ordinary collections with F.js:

```JavaScript
var logStream = F.stream();

F(logStream)
	.map(function(x) { return x * 2})
	.filter(function(x) { return x < 5})
	.each(function(x) { console.log(x) })
	.pullStream(logStream);

// Push values to the stream
logStream.push(1);
logStream.push(2);
logStream.push(3);
```

But wait, what's with the `pullStream` method? 

Remember that all iterable chains are *lazily evaluated*. This means that without an eager method at the end which pull values from a chain, none of the methods will get evaluated. So a statement like:

```JavaScript
F(logStream)
	.each(console.log.bind(console))
```

Will never get evaluated, as there's nothing pulling at the end of the iterable chain. That's why we use the `pullStream` method. Each time a value is pushed into the stream, we "pull" at the other end so the input value gets to go through the iterable chain.

The library also provides some predefined streams, such as the `eventStream` which bind an event listener on the input object and pushes all received events.

```JavaScript
F(F.eventStream(document, "keydown"))
	.property("keyCode")
	.each(console.log.bind(console))
	.pullStream(F.lastStream)
```

For other examples on streams, visit the [dedicated wiki page](https://github.com/colin-dumitru/F.js/wiki/Streams)