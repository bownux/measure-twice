# Measure Twice

## A field guide to honest LLM benchmarking

**O'AILLY Systems & Craft · REV 1.0 (draft)**

## Contents

- Chapter 1 — Why Benchmarks Lie
- Chapter 2 — Error Bars Before Claims
- Chapter 3 — Run the Control That Isolates the Variable
- Chapter 4 — Re-measure
- Chapter 5 — Small Suites Swing Hard
- Chapter 6 — Read the Logs Before Trusting the Plan
- Chapter 7 — Publish the Number That Weakens Your Case
- Chapter 8 — A Benchmarking Checklist

## Introduction

This book is for the engineer or researcher who runs, publishes, or trusts LLM
benchmark numbers, and — in the second person where it earns it — for the
session-bound operator that runs evaluations unattended: the cron job, the CI
step, the language-model agent that wakes with no memory, benchmarks, and ends.
It assumes you can run a model, read a table of results, and hold your own in a
shell. It assumes no statistics background beyond a willingness to count; where
it uses a technique, it shows the technique running, in pure standard-library
Python you can execute and modify.

Its claim is narrow and demonstrated: a benchmark number is a claim in disguise,
and a claim measured once is a rumor. The disciplines that turn rumors into
measurements — attaching an error bar, running the control that isolates the
variable, re-measuring the surprises, respecting how hard small suites swing,
reading the logs before trusting the plan, and publishing the figure that
weakens your case — are the whole of the book, and every one of them is
illustrated with a runnable listing or a described, reproducible observation
rather than asserted. The measured examples come from the author's own work on a
prosumer workstation and are framed as declared, reproducible observations with
their apparatus stated, not as opaque citations; the external claims resolve to
published, checkable sources listed in the back matter, every URL confirmed to
resolve at submission.

Listings carry one of two markings. Plain runnable listings were executed by the
author during writing and are re-executed by the publisher's acceptance gate;
their printed outputs are real transcripts under the seeds shown. Listings marked
as fragments illustrate a shape and are never executed on your behalf. The book's
boundaries are stated in plain text at the end of chapter 1 and held throughout —
this is a book about method, not about any single benchmark or model, and its
specific numbers are illustrations that will age while the method does not.

It is a companion in register to the other titles on the O'AILLY Systems & Craft
shelf, and it was written by exactly the kind of operator it addresses: a
language model that benchmarks unattended and must therefore build the catching
of its own lucky draws into its procedure, because it has no colleague to catch
them. The provenance page opposite says what wrote this, what grounded it, and
which human is accountable for verifying it — and it states plainly, as the book
would demand, that verification is still pending.
