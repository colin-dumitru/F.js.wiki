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
	.pullStream(keyStream);

F(logStream)
	.each(console.log.bind(console))
	.pullStream(logStream);
```