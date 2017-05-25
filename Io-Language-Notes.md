# Io Language Notes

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

## Collections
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

## Conditions
 - 0 is true *


**_What are some limitations of Io?_**

**Steve Dekorte:** "The cost of Io’s flexibility is that it can be slower for many common uses. That said, it also has certain advantages (such as coroutines, async sockets, and SIMD support), which can also make it much faster than even C apps written with traditional thread per socket concurrency or non-SIMD vector ops. I’ve also had some complaints that the lack of syntax can make quick visual inspection trickier. I’ve had similar problems with Lisp, so I understand. Extra syntax makes for quick reading. New users sometimes say Io has too little syntax, but they usually warm up to it."

- Io is strongly typed, even though everything is an object.

## Conditionals and Loops
- `while`, and `for` exist normally, the more generic `loop` prototype is also available.
- can optionally increment `for` loops by a specified amount
- can take optional extra arguments at your own risk
"there is no compiler to babysit you"
- optional arguments are a double edged sword. A common source of error in Javascript
- `if(condition, true code, false code)`

## Operators
- Operator table lists precedence (order of operations)
- Arguments closer to 0 bind first
- precedence can be overridden or customized

## Messages
- With message reflection you can query any characteristic of any message and act appropriately
- A message has three components: the `sender`, the `target`, and the `arguments`. In Io, the `sender` sends a message to a `target`. The target executes the message
- The `call` method gives you access to the meta information about any message
- **Unlike most languages, Io passes the message itself and the context. Then, the receivers evaluate the message** (Even javascript evaluates the arguments first)

**Example:** Say the object westley sends the message princessButtercup unless(trueLove, ("It is false" println), ("It is true" println)). The result is this flow:
1. The object westley sends the previous message.
2. Io takes the interpreted message and the context (the call sender,
target, and message) and puts it on the stack.
3. Now, princessButtercup evaluates the message. There is no unless
slot, so Io walks up the prototype chain until it finds unless.
4. Io begins executing the unless message. First, Io executes call sender doMessage(call message argAt(0)). That code simplifies to westley trueLove. If you’ve ever seen the movie The Princess Bride, you know that westley has a slot called trueLove, and the value is true.
5. The message is not false, so we’ll execute the third code block, which simplifies to westley ("It is true" println).

We’re taking advantage of the fact that Io does not execute the arguments to compute a return value to implement the unless control structure. That concept is extremely powerful.

## Reflection
- `ancestors` works its way up the `prototype` chain

**Key point:** Every object has a prototype, and those prototypes are objects that have slots. In Io, dealing with reflection has two parts. In the post office example, you saw message reflection. Object reflection means dealing with objects and the slots on those objects. No classes are involved, anywhere.

**Re: `forward` example:** While obviously powerful (you could rewrite the whole language this way if you wanted to), given the scope structure of Io (mostly global) at scale I question the safety of overriding forward or other baked in methods.

## Concurrency
### Coroutines
  - Java and C-based languages use a concurrency philosophy called pre- emptive multitasking
  - When you combine this concurrency strategy with objects that have changeable state, you wind up with programs that are hard to predict and nearly impossible to debug with the current testing strategies that most teams use
- With coroutines, applications can voluntarily give up control at reasonable times. A distributed client could relinquish control when waiting for the server. Worker processes could pause after processing queue items.
- Coroutines are the basic building blocks for higher levels of abstractions like actors
- The concurrency constructs are up-to-date and fresh. Actors, futures, and coroutines make it much easier to build multithreaded applications that are easier to test and have better performance
- Io also gives considerable thought to mutable data and how to avoid it. Having these features baked into the core libraries made it easy to learn a robust concurrency model

### Actors
- Universal concurrent primitives that can send messages, process messages, and create other actors. The messages an actor receives are concurrent. In Io, an actor places an incoming message on a queue and processes the contents of the queue with coroutines
- Threads can change each other’s state without restriction. Threads are subject to a concurrency problem called _race conditions_, where two threads access resources at the same time, leading to unpredictable results

### Futures
- A `Future` is a result object that is immediately returned from an asynchronous message call
- Since the message may take a while to process, the future becomes the result once the result is available
- If you ask for the value of a future before the result is available, **the process blocks until the value is available**
- The `futureResult` code fragment will return a future object, immediately. In Io, a future is not a proxy implementation! The `Future` will block until the result object is available. 
- The value is a `Future` object until the result arrives, and then all instances of the value point to the result object

## Strengths
- Prototype languages are generally quite malleable. You can change any slot on any object. Io takes this flexibility to the max, allowing you to quickly create the syntax you want
- Strong, modern concurrency libraries often make Io a good language for parallel processing. Let’s look at where Io is excelling today

### Footprint
- Most of the production Io applications are embedded systems. This application makes sense, since the language is small, powerful, and quite flexible

### Simplicity
- Syntax is simple, if a little confusing at first
- Allows one to get to larger concepts like metaprogramming quickly

### Flexibility
- Io’s duck typing and freedom allow you to change any slot in any object at any time. This free-wheeling nature means you can change the basic rules of the language to suit your application
- You can also override key language constructs by changing their slots directly. You can even create your own syntax quickly. (Double edged sword)

## Weaknesses
- Freedom and flexibility come at a price
- Simple syntax often makes it hard to communicate difficult concepts concisely (you may find it easy to understand how a given program uses the Io language and, at the same time, have a difficult time understanding what your program is doing)
### Community
- Right now, the Io community is very small. You cannot always find libraries in Io like you can with other languages. It’s also harder to find programmers
-  These issues are somewhat mitigated by having a good C interface (which talks to a variety of languages) and a syntax that is so easy to remember
- Good JavaScript programmers could pick up Io quickly

### Performance
 - Discussing performance in a vacuum of other issues such as concurrency and application design is not usually wise, but I should point out that Io has a number of features that will slow raw, single-threaded execution speed. This problem is somewhat mitigated by Io’s concurrency constructs, but you should still keep this limitation in mind
