# Welcome to the Java8 wiki!


## Streams :

A Stream is a tool for building up complex operations on collections using a functional approach.

Call to filter builds up a Stream recipe, but there’s nothing to force this recipe to be used. Methods such as filter that build up the Stream recipe but don’t force a new value to be generated at the end are referred to as
lazy. Methods such as count that generate a final value out of the Stream sequence arecalled eager.

If it gives you back a Stream , it’s lazy; if it gives you back another value or void , then it’s eager. This makes sense because the preferred way of using these methods is to form a sequence of lazy operations chained together and then to have a single eager operation at the end that generates your result.

It’s very easy to figure out whether an operation is eager or lazy: look at what it returns.If it gives you back a Stream , it’s lazy; if it gives you back another value or void , then it’s eager. This makes sense because the preferred way of using these methods is to form a sequence of lazy operations chained together and then to have a single eager operation at the end that generates your result