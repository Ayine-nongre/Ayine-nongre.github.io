---
published: false
title: "The Bug That Taught Me Why Distributed Systems Are Hard"
description: "How a duplicate-record bug between two services taught me about partial failure, retries and idempotency."
---

For a long time, I thought the whole “distributed systems are hard” thing was slightly exaggerated.

I knew the terminology.

Microservices.

Retries.

Idempotency.

Partial failures.

Eventual consistency.

I could explain what they meant.

Then I had to debug a real problem involving multiple services.

And suddenly, I stopped thinking they were exaggerated.

## Everything Worked… Except It Didn’t

The workflow looked simple from the outside.

A user performs an action.

Our system processes it.

Another service receives the request and completes the next step.

Done.

At least, that’s how it looks on a diagram.

In reality:

```text
User
  ↓
Service A
  ↓
Service B
```

And that’s where the fun begins.

Imagine Service A successfully processes the request.

Then it sends the request to Service B.

Service B fails.

The user gets an error.

So, as any reasonable user would, they try again.

But now Service A says:

> *“This already exists.”*

And suddenly we’re in a weird situation.

The user says:

> *“But the previous attempt failed.”*

The system says:

> *“No, it didn’t. I have a record.”*

Both are technically right.

And that’s the problem.

## The State Between Success and Failure

This was the part that really changed how I thought about distributed systems.

We often think about operations as:

```text
SUCCESS ✅
   or
FAILURE ❌
```

But with multiple services, there’s another possibility:

```text
PARTIALLY SUCCESSFUL
```

Service A succeeded.

Service B failed.

The overall operation failed from the user’s perspective.

But part of the operation already happened.

And now we have to deal with that state.

This is where things get messy.

## The Retry Made It Worse

The obvious solution seems to be:

> *“Just try again.”*

Except the second request doesn’t know that it’s a retry.

It looks like a completely new request.

So the system sees:

```text
New request
    ↓
Existing record
    ↓
Duplicate!
```

Now our attempt to recover from a failure creates another failure.

That was the moment I realized:

**Retries are only useful when the system is designed to handle retries.**

## Enter Idempotency

The solution was to make the operation idempotent.

The simplest way I can explain idempotency is:

> ***You should be able to safely do the same thing more than once without creating a different result.***

Think about pressing an elevator button.

You press it once.

Nothing seems to happen.

So you press it again.

You don’t expect the elevator to suddenly decide:

> *“You pressed the button twice. I’ll send two elevators.”*

You expect the second press to mean:

> *“Yes, I still want the same thing.”*

That’s essentially the idea behind idempotency.

## Changing How We Handle Duplicates

Instead of treating an existing record as an immediate error, the system now asks:

```text
Does this already exist?
       ↓
      Yes
       ↓
Is it the same operation?
       ↓
      Yes
       ↓
What has already happened?
       ↓
Continue from there
```

So if the first request partially succeeded, the next request doesn’t start blindly from the beginning.

It checks the current state and continues.

And if the operation had already completed?

No problem.

Return success.

The important thing is that repeated requests converge toward the same outcome instead of creating more problems.

## The Part I Didn’t Appreciate Before

Before this experience, I thought idempotency was mostly an API design concept.

Something like:

```text
Idempotency-Key: abc-123
```

Send the same key again and don’t process the request twice.

That’s part of it.

But the deeper idea is much bigger.

You have to design the entire workflow around the possibility that:

- A request can arrive twice.
- A response can disappear.
- A service can timeout after successfully processing something.
- One service can succeed while another fails.
- A user can retry an operation that actually succeeded.
- Your system can know something the user doesn’t.

Once you start thinking this way, idempotency becomes less of a feature and more of a mindset.

## The Real Lesson

This experience taught me that distributed systems aren’t difficult because there are many services.

They’re difficult because **each service has its own reality.**

Service A might say:

> *“Everything is fine.”*

Service B might say:

> *“I’ve never seen this request.”*

The client might say:

> *“I got an error.”*

And somehow…

**all three can be telling the truth.**

That’s the real challenge.

You’re not just writing code anymore.

You’re designing how your system behaves when the world is unreliable.

Networks fail.

Services fail.

Responses disappear.

Requests get duplicated.

And users retry.

The best systems aren’t the ones where nothing goes wrong.

They’re the ones where **something going wrong doesn’t leave the system permanently broken.**

That’s probably the biggest lesson I took away from this experience.

I went into the problem trying to fix a duplicate-record bug.

I came out with a much better understanding of distributed systems.

And now, when someone says:

> *“Just retry the request.”*

I have a completely different response:

**“Sure. But is the system ready for the retry?”**
