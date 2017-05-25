## Io Language Notes

"I found that after Io, I had a much stronger understanding of how JavaScript worked."
- Prototypical Inheritance
- Rich Libraries (supposedly)
- Focus on Embedding
- prototypical inheritance is explicitly conveyed in syntax i.e `clone` and `proto`
- Objects are collections of slots (key value properties)
- Types are an enforced convention in Io. Only Objects w/ Uppercase names will have a `type` slot
- A `method()` is an object, so can assign it to a slot
- `proto` gets you the prototype of a given object
- There’s a master namespace called Lobby that contains all the named objects
- Slots contain objects, including method objects
- A message returns the value in a slot or invokes the method in a slot
- `List` (ordered collection) and `Map` (key value collection) are built in collections

### List:
 - average
 - sum
 - at(index)
 - append(value)
 - pop
 - prepend(value)
 - isEmpty

### Map:
 - atPut(key, value)
 - at(key) => value
 - asObject
 - asList
 - keys
 - size## 

### Conditions
 - 0 is true *


**_What are some limitations of Io?_**

**Steve Dekorte:** "The cost of Io’s flexibility is that it can be slower for many common uses. That said, it also has certain advantages (such as coroutines, async sockets, and SIMD support), which can also make it much faster than even C apps written with traditional thread per socket concurrency or non-SIMD vector ops. I’ve also had some complaints that the lack of syntax can make quick visual inspection trickier. I’ve had similar problems with Lisp, so I understand. Extra syntax makes for quick reading. New users sometimes say Io has too little syntax, but they usually warm up to it."

- Io is strongly typed, even though everything is an object.

### Conditionals and Loops
- `while`, and `for` exist normally, the more generic `loop` prototype is also available.
- can optionally increment `for` loops by a specified amount
- can take optional extra arguments at your own risk
"there is no compiler to babysit you"
- optional arguments are a double edged sword. A common source of error in Javascript
- `if(condition, true code, false code)`
