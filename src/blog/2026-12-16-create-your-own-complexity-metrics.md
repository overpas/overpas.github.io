---
title: "Create your own complexity metrics"
date: 2026-12-16
summary: "How to weigh properties, parameters and calls to measure the complexity of Kotlin functions, classes and files."
---

A class or a file has a tendency to grow. As it grows, it might take on more responsibilities and become harder to understand and maintain. Everyone knows that. This becomes even more of a hassle with agents writing the code. There are already numerous metrics that help measure and limit this growth, including cyclomatic complexity and cognitive complexity. There's also Weighted Methods per Class (WMC), which is defined as the sum of the complexities of a class's methods. The definition leaves the choice of method weight open.

However, these metrics might not give you the full picture of how complex a class or file is, even when you combine them with limits on the number of methods and parameters. Each limit applies separately, so the counts don't contribute to a common score. Here's how you can create a complexity metric tailored to Kotlin and your own tastes. You can follow the same process for your project and tech stack.

## Heuristic #1: class collaborators add complexity

Say you inject one more dependency into a class and add a one-liner that delegates a call to it.

```kotlin
class Printer(private val output: Appendable) {
    fun print(text: String) = output.append(text)
}
```

How many times can you do that before you hit the cyclomatic complexity limit for a function? As many times as you want.

Give the class 1 point for the property, 1 for the function and 1 for the call to `append`. Each time you add another collaborator and a similar one-liner, the class score goes up by 3. Visibility makes no difference. A `private val` in the primary constructor counts just like a property declared in the class body.

How much more would you charge for a property with a complicated type? One option is to count the types you have to read.

```kotlin
class Index(
    val name: String,                      // 1
    val tags: List<String>,                // 2
    val pages: Map<String, List<Int>>,     // 4
    val compare: (String, String) -> Int,  // 4
)
```

Count 1 point each for `Map`, `String`, `List` and `Int`. The function type costs 1 for the function itself, 2 for its inputs and 1 for its return type. An abstract property costs a flat 1. An inferred type also costs 1.

```kotlin
interface Book {
    val chapters: List<String>  // 1
}

class Title(raw: String) {
    var text = raw.trim()       // 1 for the inferred type, 1 for trim
        set(value) {
            field = value.trim() // 1 more for trim
        }

    val uppercase: String
        get() = text.uppercase() // 1 for String, 1 for uppercase

    val originalWords by lazy { raw.split(" ") }
}
```

How much logic could you hide in a property if only its type counted? In Kotlin, pretty much all the logic of a class. That's why calls in initializers, getters, setters and delegates count too.

The two calls to `trim` bring `text` to 3 points. For `originalWords`, add 1 for the inferred type, 1 for `lazy` and 1.25 for `split` inside the lambda. That's 3.25, which detekt rounds to 3.3 in the report.

## Heuristic #2: function parameters add complexity

Suppose you add a second parameter to a function. Should that cost you one extra point regardless of what the function does? If there are 30 calls in the body, you might have to go through all 30 to figure out which of them depend on the new parameter.

One option is to multiply the cost of the function by the number of parameters. Now consider a composable with 13 parameters. Would you want every call in its body to cost 13 times as much?

Using the square root of the number of value parameters gives you a gentler increase.

```text
function cost = max(1, √parameterCount) × (1 + sum of call costs)
```

```kotlin
interface Canvas {
    fun clear()                                       // 1
    fun moveTo(x: Int, y: Int)                        // √2 ≈ 1.41
    fun drawLine(x1: Int, y1: Int, x2: Int, y2: Int) // 2
}
```

The 1 inside the parentheses ensures that even a function without a body has a cost. The multiplier stays at 1 for zero or one parameter. With four parameters, it doubles the cost of the declaration and every call in the body.

```kotlin
fun echo(text: String) =
    println(text)          // 1 × (1 + 1) = 2

fun echo(a: Int, b: Int, c: Int, d: Int) =
    println("$a $b $c $d") // 2 × (1 + 1) = 4
```

## Heuristic #3: function calls & operators add complexity

Every call starts at 1 point. How much extra would you charge for a call four steps down a chain? How about one nested four levels deep?

You can usually read a chain from the top down. To figure out when a deeply nested call gets executed, you might have to go back and check a couple of conditions, a loop and a callback. That's why nesting carries more weight here.

```text
call cost = 1 + 0.25 × nesting level + 0.1 × number of preceding calls in the chain
```

```kotlin
fun clean(lines: List<String>) =
    lines
        .map { it.trim() } // map 1, trim 1.25
        .distinct()        // 1.1
        .sorted()          // 1.2
```

The call to `trim` is inside a lambda. It doesn't extend the chain that starts at `map`. Nesting and chaining can also apply to the same call.

```kotlin
fun printNames(names: List<String>) {
    for (name in names) {
        if (name.isNotBlank()) { // isNotBlank 1.25
            println(name.trim().lowercase())
        }
    }
}
```

The condition is inside the loop. Only the body of the `if` adds another level. Both `println` and `trim` cost 1.5. The call to `lowercase` follows `trim`, so it costs `1 + 2 × 0.25 + 0.1 = 1.6`.

Here's how much logic a single property can hide.

```kotlin
data class Player(val playing: Boolean)

val update = { player: Player, action: String ->
    when (action) {
        "play" -> player.copy(playing = true)
        "pause" -> player.copy(playing = false)
        else -> player
    }
}
```

Each `copy` is inside a lambda and a `when` branch. That's 1.5 per call, plus 1 for the inferred type of `update`, for a total of 4. One property in the codebase used to tune this metric had 13 such calls. That's 19.5 points just for the copies.

Would you charge for `a.plus(b)` and let `a + b` go for free? The rule counts both. Constructor calls, infix calls, indexing and operators such as `&&`, `||` and `?:` count too.

```kotlin
fun next(n: Int) = n + 1                        // + costs 1
fun first(items: List<String>) = items[0]       // [] costs 1
fun label(name: String?) = name ?: "Untitled"   // ?: costs 1
fun range(end: Int) = 0 until end               // until costs 1
fun ready(a: Boolean, b: Boolean, c: Boolean) =
    a && b || c                                 // && and || cost 1 each
fun newBuffer() = StringBuilder()                // constructor call costs 1
```

These comments give the cost of the calls alone. For example, `next` costs 2 once you include the function itself.

### Add up the class and file scores

Add up the costs of the properties and functions in a class. Treat an `init` block as a function with no parameters and a secondary constructor as a function with its declared parameters.

```kotlin
class Log(private val name: String) {       // name costs 1
    init {
        println(name)                      // init costs 1 + 1 = 2
    }

    constructor() : this("default")        // 1
}
```

`Log` scores 4. The rule counts the secondary constructor itself, but the delegation to `this` adds no extra call.

What happens if you move a nested class to the top level of the same file?

```kotlin
class Shelf(val name: String) {
    class Position(val row: Int, val column: Int)

    inner class Label {
        fun text() = name.uppercase()
    }
}
```

`Position` scores 2 for its two properties and adds 1 to `Shelf`. An `inner` class has access to its enclosing instance, so `Label` contributes its full score of 2. Including 1 for `name`, that brings `Shelf` to 4.

For the file score, count every property and function once, including top-level declarations. That's `1 + 2 + 2 = 5`. Move `Position` out of `Shelf` and the class score drops to 3. The file still scores 5.

## Tune the thresholds on your codebase

I called the detekt rule that implements this metric is `WeightedComplexity`. Set the limits to 0 for one run, then sort the functions, classes and files by score. Look at the highest scores in each group. Are these the functions, classes and files you'd expect to be hard to maintain?

Suppose most of the highest-scoring classes are tests. A test class can grow quite large simply because it covers many cases, each of which is easy to follow. If you raise the class limit to accommodate those tests, which production classes will slip through?

That's why tests have their own limits. The rule also scores `@Composable` functions and getters separately. You can tune the limits for declarative UI code independently of the limits for regular functions, even when they share a file.

Pick a tentative limit for each group and read a few examples on either side of it. Would you flag the ones just above the limit in a code review? Is there anything just below it that you'd flag too? Adjust the limit and check again.

## Profit

How do the scores compare when you run detekt on the same piece of code?

```kotlin
class Catalog(private val titles: List<String>) {
    fun search(query: String, ignoreCase: Boolean, offset: Int, limit: Int) =
        titles
            .filter { it.contains(query, ignoreCase) }
            .sorted()
            .drop(offset)
            .take(limit)
}
```

| Metric                       | Scope     | Score |
| ---------------------------- | --------- | ----- |
| Cyclomatic complexity        | `search`  | 1     |
| Cognitive complexity         | `search`  | 0     |
| Weighted function complexity | `search`  | 13.7  |
| Weighted class complexity    | `Catalog` | 15.7  |

There are no explicit branches or loops in `search`. If you use the cyclomatic complexity of each explicitly declared function as its weight, the WMC of the class is 1.

There are, however, four parameters and five calls. The four calls in the chain cost `1 + 1.1 + 1.2 + 1.3 = 4.6`. The call to `contains` inside the lambda costs 1.25. Add 1 for the function itself and multiply by √4. That's `(1 + 4.6 + 1.25) × 2 = 13.7`. The `titles` property adds another 2, bringing the class score to 15.7.

Every time you add a function like `search`, the class score grows, even if none of those functions contains a single branch.
