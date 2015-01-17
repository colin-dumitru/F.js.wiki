Make sure you have first read through the basic overview of [F.js](https://github.com/colin-dumitru/F.js/wiki)

## F.stream()

Creates a new empty stream. The instance value will be set on the `F.lastStream` static property for easier method chaining.

**Usage**
<pre>
F.stream(&lt;buffer size&gt;)
</pre>

* **buffer size** - (optional) the size of the internal buffer. When the `next` method is called on a buffer, a value is consumed from the buffer. Defaults to 1 if no argument is passed.
* **return** - a new stream instance.
  
**Examples**

```JavaScript
F.stream()
	.then(console.log.bind(console))

F.lastStream.pushAll([1, 2, 3]);

var buffered = F.stream(2);

buffered.pushAll([1, 2, 3]);

buffered.next(); //output is 2
buffered.next(); //output is 3
buffered.next(); //output is undefined
```

## F.eventStream()

Creates a new stream which pushes values received from an event handler. The input object on which to attach the event handler must either have an `addEventListener` method (regular DOM objects), or an `on` method (jQuery objects). The input events are directly passed down the filter chain.

**Usage**
<pre>
F.eventStream(&lt;object&gt;, &lt;event name&gt;)
F.estream(&lt;object&gt;, &lt;event name&gt;)
</pre>

* **object** - the object on which to attach the event handler. Must either have an `addEventListener` method , or an `on` method (jQuery objects)
* **event name** - the event name which will be passed to the attach method.
* **return** - a new stream instance.
  
**Examples**

```JavaScript
F.eventStream(document, "mousemove")
	.then(console.log.bind(console))
```

## F.multiplexStream()

Creates a new multiplexing stream, which combines one or more streams.

**Usage**
<pre>
F.multiplexStream(&lt;stream&gt;...)
F.mplex(&lt;stream&gt;...)
</pre>

* **stream** - the streams to multiplex. Can either be an array of streams or passed as varargs.
* **return** - a new stream instance.
  
**Examples**

```JavaScript
var s1 = F.stream(),
	s2 = F.stream(),
	s3 = F.stream(),

	multiplex = F.multiplexStream(s1, s2, s3);

F(multiplex)
	.filter(function(val) {
		return val % 2 == 0;
	})
	.map(function(val) {
		return val * 2;
	})
	.each(console.log.bind(console))
	.pullStream();

s3.push(1);
s2.push(2);
s1.push(3);
s3.push(4);
s3.push(5);

// Output is 4, 8
```

## F.intervalStream()

Creates a new stream which pushes a constant value at a set period of time.

**Usage**
<pre>
F.intervalStream(&lt;value&gt;, &lt;interval&gt;)
</pre>

* **value** - the constant value to push through the stream.
* **interval** - how often should the value get pushed (in milliseconds).
* **return** - a new stream instance.
  
**Examples**

```JavaScript
var stream = F.intervalStream("Colin", 1000);

F(stream)
	.drop(2)
	.pullStream(P.limit(3))
	.then(function(values) {
		console.log(values);
	});

// Output [ "Colin" ]
```

## F.timerStream()

Creates a new stream which pushes a constant value once, after a set period of time. 
The stream is stopped after the value is pushed. You can also stop a stream before the timeout expires.

**Usage**
<pre>
F.timerStream(&lt;value&gt;, &lt;interval&gt;)
</pre>

* **value** - the constant value to push through the stream.
* **interval** - the delay in milliseconds before pushing the value. The stream can be canceled before the value is pushed.
* **return** - a new stream instance.
  
**Examples**

```JavaScript
var stream = F.timerStream("Colin", 10);

F(stream)
	.drop(1)
	.pullStream()
	.then(function(values) {
		console.log(values);
	});

// Output [ ] (Empty array)
```

## Stream.then()

Attaches a new callback which will get called when an event is pushed into the stream.

**Usage**
<pre>
F.then(&lt;callback&gt;)
</pre>

* **callback** - the callback which will get called on new values.
* **return** - the same stream instance.
  
**Examples**

```JavaScript
F.stream()
	.then(console.log.bind(console))
	.then(alert.bind(window))

F.lastStream.pushAll([1, 2, 3, 4]);
```

## Stream.done()

Attaches a new callback which will get called when the stream is stoped and will no longer send values.

**Usage**
<pre>
F.done(&lt;callback&gt;)
</pre>

* **callback** - the callback which will get called when the stream is stopped.
* **return** - the same stream instance.
  
**Examples**

```JavaScript
F.stream()
	.then(console.log.bind(console))
	.done(function() {
		console.log("Stream is done");
	})

F.lastStream.pushAll([1, 2, 3, 4]);
F.lastStream.stop();
```

## Stream.push()

Pushes a new value to the stream. All event listeners attached with the `then` method will get fired in the order in which they were attached. If the stream is stopped, then the values will be ignored.

If the internal buffer is full, then the first value from the buffer is discarded before pushing the new value.

**Usage**
<pre>
F.push(&lt;value&gt;)
</pre>

* **value** - the value which will get pushed into the stream.
* **return** - the same stream instance.
  
**Examples**

```JavaScript
F.stream()
	.then(console.log.bind(console));

F.lastStream.push(1);
F.lastStream.push("Hello");
F.lastStream.stop();
F.lastStream.push("Value is ignored");
```

## Stream.bindPush()

Binds the `Stream.push` method on a stream instance. Shorthand for `stream.push.bind(stream)`.

**Usage**
<pre>
F.bindPush()
</pre>

* **return** - a new function which, when called, will call the `push` method on the original stream object.
  
**Examples**

```JavaScript
var stream = F.stream(),
	pushValue = stream.bindPush();

F(stream)
	.log()
	.pullStream();

pushValue("Hello");
pushValue("There");
```

## Stream.pushAll()

Pushes all values from the input array. The `then` callback will get called with each value in the array.

**Usage**
<pre>
F.pushAll(&lt;values&gt;)
</pre>

* **values** - an array of values which will get pushed.
* **return** - the same stream instance.
  
**Examples**

```JavaScript
F.stream()
	.then(console.log.bind(console));

F.lastStream.pushAll([1, "Hello", "World"])
```

## Stream.next()

Consumes a value from the internal buffer.
* `value` - the last value which was pushed to the stream (or `undefined` is the stream is stopped or no values have been pushed).
* `done` - if the stream has been stopped and no more values will be pushed.

**Usage**
<pre>
F.next()
</pre>

* **return** - the last value which was pushed inside the stream.
  
**Examples**

```JavaScript
var stream = F.stream();

stream.pushAll([1, "Hello", "World"])
console.log(stream.next().value); //output is "World"

stream.push("Bye Bye");
console.log(stream.next().value); //output is "Bye Bye"

stream.stop();
console.log(stream.next().value); //output is "undefined"
console.log(stream.next().done); //output is true

```

## Stream.stop()

Stops the stream. All subsequent calls to `push` and `pushAll` will be ignored. All `done` handlers will get fired in the order in which they were registered.

**Usage**
<pre>
F.done()
</pre>

* **return** - the same stream instance.
  
**Examples**

```JavaScript
var stream = F.stream();

stream
	.then(console.log.bind(console))
	.done(function() {
		console.log("Done was called");
	});

stream.pushAll([1, "Hello", "World"]);
stream.stop();

```

## Stream.throttle()

Limits the rate at which values can be pushed into a stream. The values are always pushed into a buffer, and when enough time passes between flushes, the stream sends the values to it's observers.

**Usage**
<pre>
F.throttle(&lt;rate&gt;)
</pre>

* **rate** - the maximum rate in milliseconds in which a value can be pushed to a stream.
* **return** - the same stream instance.
  
**Examples**

```JavaScript
F(F.eventStream(document, "keydown").throttle(1000))
  .each(function(values) {
    console.log("You pressed: " 
      + F(values)
          .property("keyCode")
          .toArray()
          .join(",")
    );
  })
  .pullStream();
```

## Iterable.feedStream()
`lazy`

Pushes each input element into the given stream. The same input value is passed along the chain.

**Usage**
<pre>
F(...).feedStream(&lt;stream&gt;)
</pre>

* **stream** - the feed in which to push values.
* **return** - a new chainable iterable.
  
**Examples**

```JavaScript
var keyStream = F.eventStream(document, "keydown"),
	logStream = F.stream();

F(keyStream)
	.property("keyCode")
	.feedStream(logStream)
	.pullStream();

F(logStream)
	.each(console.log.bind(console))
	.pullStream();
```

## Iterable.pullStream()
`eager`

Pulls values from a stream down the iterable chain when a new value is pushed. By default, the stream passed initially to the `F(...)` method is pulled, but you can override this behaviour and pass any stream as input. As an example, you can have an ES6 generator as input which generates values when another value is pushed to the stream.

As some F.js methods are lazy (such as `map` or `filter`) values need to be pulled by an eager method at the end of a chain for the lazy methods to be evaluated. The `pullStream` method "pulls" a value each time a stream is resolved.

This method returns a promise which is resolved when the stream is stopped. The value passed to the promise is an array with all the values pushed to the stream.

**Usage**
<pre>
F(...).pullStream([&lt;stream&gt;] [, &lt;predicate&gt;])
</pre>

* **stream** - Optional stream which signal when a value should be pulled from the iterable chain. By default, the top level stream is used which was passed initially to the `F(...)` method.
* **pred** - Optional predicate which will stop the iterable chain and resolve the returned promise. 
* **return** - a new promise which is resolved when the input stream is stopped.
  
**Examples**

```JavaScript
var logStream = F.stream();

F(logStream)
	.map(function(x) {
		return "Hi " + x;
	})
	.pullStream(P.limit(2))
	.then(function(values) {
		console.log(values.join(", "));
	});

logStream.push("Jim");
logStream.push("Kim");
```

```JavaScript
function* fibonacci() {
  let a = 0, b = 1;

  while(true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

F(fibonacci())
  .log()
  .pullStream(F.intervalStream(12, 1000));
```