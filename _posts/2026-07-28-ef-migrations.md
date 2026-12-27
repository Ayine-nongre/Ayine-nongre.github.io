---
title: "How I Reduced Build Time from Over 5 Minutes to Under 30 Seconds by Consolidating 400+ Entity Framework Migrations"
description: "A production case study on finding and fixing accumulated Entity Framework migration debt, cutting build time by over 90%."
---

As developers, we often focus on optimizing application performance for our users, but we sometimes overlook something just as important our own developer experience.

In our case, one of the biggest pain points wasn’t the application itself; it was the build process.

A full build consistently took more than five minutes in our development environment, with even longer build times in staging and production. Waiting for builds became a normal part of the workflow, but the cumulative cost was significant. Every feature, bug fix, and deployment involved unnecessary delays.

Instead of accepting the slowdown as the project grew, I decided to investigate.

## Understanding the Problem

My first assumption was that the issue could be caused by project dependencies or build configuration. However, after profiling the build process and experimenting with different approaches, one pattern stood out.

Our project contained more than 400 Entity Framework migration files.

These migrations represented every schema change made since the project was first created. While migrations are essential for tracking database evolution, maintaining hundreds of historical migrations introduced noticeable overhead during builds and deployments.

The application itself only cared about the current database schema. The historical evolution had become more of an archive than an operational necessity.

## Planning Before Making Changes

Deleting hundreds of migrations without a recovery plan would have been risky.

Before touching anything, I established multiple rollback points.

I created:

- A `last-stable` branch containing the untouched project.
- A separate `buildtimeoptimization` branch where all changes would be made.

Next, I backed up the `__EFMigrationsHistory` table from the database into a backup table. This ensured I could restore the original migration history if anything went wrong.

Only after having reliable rollback options did I begin modifying the migration structure.

## The Solution

The goal wasn’t simply to delete migrations it was to create a new baseline that accurately represented the current database.

The process looked like this:

1. Back up the migration history from the database.
2. Clear the original migration history.
3. Delete the existing 400+ migration files from the project.
4. Generate a new Initial Migration representing the current schema.
5. Apply and verify the migration.
6. Thoroughly test the application.

The database schema remained exactly the same.

The only thing that changed was how Entity Framework understood the history of that schema.

## The Results

The impact was immediate.

- **Before:** 5+ minutes
- **After:** less than 30 seconds

That’s a reduction of over 90%.

More importantly, the improvement affected every stage of development.

Developers received feedback faster.

Testing cycles became significantly shorter.

Deployments moved through staging and production more quickly.

Code reviews became less disruptive because waiting for builds was no longer part of the process.

The optimization didn’t add a single new feature for users—but it made the entire engineering team more productive.

## Lessons Learned

### 1. Technical debt isn’t always visible

Not all technical debt causes bugs.

Some of it quietly slows down everyone on the team every single day.

### 2. Measure before optimizing

I didn’t begin by deleting migrations.

I first investigated the build process, experimented with possible causes, and identified the biggest bottleneck before making any changes.

### 3. Always have a rollback strategy

Large refactoring efforts should never rely on hope.

Having backup branches and a copy of the migration history meant every change could be reversed if necessary.

### 4. Optimize the developer experience

Performance isn’t only about making applications faster.

Improving the speed of builds, testing, and deployments compounds over time, increasing the productivity of every engineer on the team.

## A Word of Caution

Migration squashing or resetting isn’t something I’d recommend doing frequently.

Historical migrations are valuable for long-lived projects, especially those maintained by multiple teams or deployed across different customer environments.

This approach works best when:

- Every environment is already on the latest schema.
- You have reliable backups.
- You have tested the new baseline thoroughly.
- Your team agrees on resetting the migration history.

Otherwise, keeping the migration history intact is usually the safer option.

## Final Thoughts

This project reinforced an important lesson for me.

Sometimes the highest-impact engineering work isn’t building new functionality it’s removing friction.

Reducing our build time from over five minutes to under thirty seconds didn’t change what our software could do.

It changed how quickly we could build, test, review, and ship improvements.

And sometimes, making the team faster is the biggest feature you can deliver.
