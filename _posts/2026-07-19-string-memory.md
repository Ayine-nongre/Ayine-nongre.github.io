---
title: "Back to Basics: What String Concatenation Taught Me About Memory in C#"
description: "What repeated string concatenation does to memory in C#, measured against StringBuilder over 1,000 iterations."
---

Today, I went back to the basics. Nothing fancy. No advanced features. No design patterns. Just **strings** in C# and I'm glad I did.

Most of us know that **strings in C# are reference types and immutable**. Once a string is created, it cannot be modified. Any operation that appears to change a string actually creates a new one.

This immutability brings some nice benefits. One of them is **string interning**, where identical string literals can share the same instance in memory instead of allocating multiple copies. It's a simple optimization that's both clean and efficient.

## Then I Started Thinking...

What actually happens when we repeatedly concatenate strings using `+=` inside a loop?

Since strings are immutable, every concatenation creates a **brand-new string object**. The previous one becomes eligible for garbage collection because it can no longer be modified.

To see this in action, I wrote a simple loop that concatenated the numbers **0–999** into a string.

```csharp
var s = "";

Console.WriteLine(GC.GetTotalMemory(false));
for (var i = 0; i < 1000; i++)
{
    s += i;
}
Console.WriteLine(GC.GetTotalMemory(false));
```

Before the loop, memory usage was:

**48,712 bytes**

After the loop:

**2,945,144 bytes**

That jump was uncomfortable. The code worked perfectly. The output was exactly what I expected. But under the hood, hundreds of temporary string objects had been created and discarded.

## The StringBuilder Experiment

Next, I ran the exact same experiment using `StringBuilder`, the result was dramatically different.

```csharp
using System.Text;

var s = new StringBuilder();

Console.WriteLine(GC.GetTotalMemory(false));
for (var i = 0; i < 1000; i++)
{
    s.Append(i);
}
Console.WriteLine(GC.GetTotalMemory(false));
```

Memory usage went from:

**48,712 bytes → 94,592 bytes**

Same task. Same output. Completely different memory behavior.

Unlike string concatenation, `StringBuilder` maintains a mutable buffer internally. Instead of creating a new object every time text is appended, it expands the existing buffer when necessary, dramatically reducing unnecessary allocations.

## Why This Matters

For a small script, the difference may not seem important.

But imagine code that's processing thousands of records, generating reports, building JSON payloads, or handling requests on a busy web server.

Repeated string concatenation means:

- More object allocations.
- More work for the garbage collector.
- Increased memory pressure.
- Reduced performance as applications scale.


`StringBuilder` exists for a reason, and understanding *why* it's faster is far more valuable than simply memorizing *when* to use it.

## The Bigger Lesson

Going back to the basics isn't about relearning syntax.

It's about understanding what your code is actually doing beneath the surface.

Those foundational concepts are often where the biggest performance wins are hiding.

Sometimes the most valuable thing you can do as a developer isn't learning a new framework—it's revisiting something you've used for years and asking one simple question:

**"What is actually happening under the hood?"**

That's where the real learning begins.
