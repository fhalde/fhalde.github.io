---
title: "Understanding Formal Verification Through Truth Tables"
date: 2026-11-20T11:52:32+01:00
draft: false
truthtableLabels:
  "N": nocache
  "C": cache call
  "H": hit
  "R": from cache
  "D": db call
  "P": program
---

I find truth tables to be a particularly nice way of developing an intuition for formal verification without getting into the mechanics of it.

Let's see how this works with a simple Python function.

## Modelling program behaviour

Consider a fairly ordinary piece of Python code that retrieves a user from a database, with a cache in front of it.

```python
def get_user(id, nocache):
    if not nocache:
        user = cache.get(id)
        if user is not None:
            return user

    return database.get(id)
```

Suppose we want to verify that the database is only ever called after the cache has been checked.

Let's begin by defining a few boolean variables to represent different aspects of our program's execution:

- `N`: the value of **n**ocache.
- `C`: whether the **c**ache is called.
- `H`: whether the cache lookup is a **h**it, returning a non-None value.
- `D`: whether the **d**atabase is called.
- `R`: whether the **r**eturn value comes from the cache.

To understand why we're doing this, let's look at the first two lines of our function:

```python
if not nocache:
    user = cache.get(id)
```

{{< truthtable >}}
| N | C | Possible execution? | Why |
|---|---|---|---|
| F | F | F | The cache should have been called |
| F | T | T | |
| T | F | T | |
| T | T | F | The cache should have been bypassed |
{{< /truthtable >}}

Only two of these assignments are consistent with our implementation. If you've read Hillel Wayne's [Logic for Programmers](https://leanpub.com/logic), you'll recognise this as a biconditional:

`C ↔ ¬N` – `cache.get()` is invoked **if and only if** `nocache` is **false**.

We can capture the remaining relationships in the same way:

`R ↔ (C ∧ H)` – A value is returned from the cache **if and only if** the cache is consulted **and** the lookup returns a non-None value.

`D ↔ ¬R` – The database is consulted **if and only if** we **haven't** returned a cached value.

Combining these expressions, we get a formula that determines whether a given assignment is consistent with our program's behaviour:

`P = (C ↔ ¬N) ∧ (R ↔ (C ∧ H)) ∧ (D ↔ ¬R)`

Of the 32 possible assignments of these five variables, only four satisfy `P`:

{{< truthtable >}}
| N | C | H | R | D | P |
|---|---|---|---|---|---|
| F | T | F | F | T | T |
| F | T | T | T | F | T |
| T | F | F | F | T | T |
| T | F | T | F | T | T |
{{< /truthtable >}}

You can [try this out yourself](https://web.stanford.edu/class/cs103/tools/truth-table-tool/index.html) by pasting the boolean expression for `P`.

Every other assignment describes something our program cannot do, such as consulting the cache when `nocache` is true.

We now have a logical representation of what our program can and cannot do.

## Verifying a property

Recall the property we want to verify:

> **Whenever** the database is consulted, the cache must have been checked first.

Since `D` indicates that the database is consulted and `C` that the cache is called, we can express our requirement as:

`D → C` – If the database is consulted, the cache must have been called.

Rather than proving that the requirement holds for every execution, we look for one that violates it: an assignment that satisfies both the program and the negation of the requirement.

`P ∧ ¬(D → C)`

Let's add a column for `¬(D → C)` to our truth table:

{{< truthtable >}}
| N | C | H | R | D | P | ¬(D → C) |
|---|---|---|---|---|---|---|
| F | T | F | F | T | T | F |
| F | T | T | T | F | T | F |
| **T** | **F** | **F** | **F** | **T** | **T** | **T** |
| **T** | **F** | **T** | **F** | **T** | **T** | **T** |
{{< /truthtable >}}

The highlighted rows satisfy `P ∧ ¬(D → C)`: the database is consulted without the cache being called.

This isn't a bug in our program, though. When `nocache` is true, skipping the cache is exactly what we want. Our requirement was too strong. What we actually meant is:

`(D ∧ ¬N) → C` – If the database is consulted **and** `nocache` is **false**, the cache must have been called.

Asking the question again:

`P ∧ ¬((D ∧ ¬N) → C)`

{{< truthtable >}}
| N | C | H | R | D | P | ¬((D ∧ ¬N) → C) |
|---|---|---|---|---|---|---|
| F | T | F | F | T | T | F |
| F | T | T | T | F | T | F |
| T | F | F | F | T | T | F |
| T | F | T | F | T | T | F |
{{< /truthtable >}}

`¬((D ∧ ¬N) → C)` is false in every row where `P` holds, so `P ∧ ¬((D ∧ ¬N) → C)` is unsatisfiable.

We've shown that our requirement holds for every execution represented by our model.

In general, given a formula `P` representing a program and a formula `Q` representing a requirement, verification amounts to checking whether `P ∧ ¬Q` is satisfiable.

If it is not, then `P → Q` – every assignment that satisfies our program also satisfies our requirement.

## Introducing a bug

Now suppose someone refactors the function and gets a condition wrong:

```python
def get_user(id, nocache):
    if nocache:
        user = cache.get(id)
        if user is not None:
            return user

    return database.get(id)
```

The condition has been inverted: the cache is now consulted only when it should be bypassed. `nocache` is a confusing name after all!

Our model becomes:

`P = (C ↔ N) ∧ (R ↔ (C ∧ H)) ∧ (D ↔ ¬R)`

Our truth table now looks like this:

{{< truthtable >}}
| N | C | H | R | D | P | ¬((D ∧ ¬N) → C) |
|---|---|---|---|---|---|---|
| **F** | **F** | **F** | **F** | **T** | **T** | **T** |
| **F** | **F** | **T** | **F** | **T** | **T** | **T** |
| T | T | F | F | T | T | F |
| T | T | T | T | F | T | F |
{{< /truthtable >}}

Asking the same question as before:

`P ∧ ¬((D ∧ ¬N) → C)`

The highlighted rows are counterexamples to our requirement.

## Where SAT solvers come in

What we've been doing by hand is the boolean satisfiability problem, or SAT: given a boolean formula, is there an assignment that makes it true? A SAT solver answers that question for us.

Now imagine doing this with 50 variables.

| Boolean variables | Possible assignments |
|:---:|:---:|
| 5 | 32 |
| 10 | 1,024 |
| 20 | 1,048,576 |
| 30 | 1,073,741,824 |
| 50 | 1,125,899,906,842,624 |

## Going beyond boolean variables

We aren't limited to booleans.

Consider a function that calculates the delay between retry attempts.

```python
def retry_delay(attempt: int) -> int:
    delay = attempt * 10

    if delay > 60:
        return 60

    return delay
```

Suppose we want to verify that the returned delay never exceeds 60 seconds.

We could introduce boolean variables for the branch conditions, but doing so would discard information about the actual numerical values and the arithmetic relationships between them.

Instead, we introduce integer variables:

- `A`: the attempt number.
- `D`: the calculated delay.
- `R`: the returned delay.

The implementation can be expressed as:

`P = (D = 10 * A) ∧ ((D > 60) → (R = 60)) ∧ ((D ≤ 60) → (R = D))`

We can now ask questions about it:

- `P ∧ (R > 60)` – Can the returned delay exceed 60 seconds?
- `P ∧ (R < 0)` – Can the returned delay be negative?
- `P ∧ (A ≥ 0) ∧ (R < 0)` – If negative attempt numbers aren't valid inputs, can the returned delay still be negative?

Our variables now range over infinitely many values, so a truth table is out of the question. SMT (Satisfiability Modulo Theories) solvers extend satisfiability solving to mathematical theories such as integer arithmetic, real arithmetic, arrays, strings, etc.

Here are the same three questions in SMT-LIB 2, the standard input format for SMT solvers:

```lisp
(declare-const A Int) ; attempt number
(declare-const D Int) ; calculated delay
(declare-const R Int) ; returned delay

; P = (D = 10 * A) ∧ ((D > 60) → (R = 60)) ∧ ((D ≤ 60) → (R = D))
(define-fun P () Bool
  (and (= D (* 10 A))
       (=> (> D 60) (= R 60))
       (=> (<= D 60) (= R D))))

; Can the returned delay exceed 60?  P ∧ (R > 60)
(push 1)
(assert P)
(assert (> R 60))
(check-sat)            ; unsat: the delay never exceeds 60
(pop 1)

; Can the returned delay be negative?  P ∧ (R < 0)
(push 1)
(assert P)
(assert (< R 0))
(check-sat)            ; sat: a negative delay is possible
(get-model)            ; shows the assignment, e.g. A = -1
(pop 1)

; With the precondition:  P ∧ (A ≥ 0) ∧ (R < 0)
(push 1)
(assert P)
(assert (>= A 0))
(assert (< R 0))
(check-sat)            ; unsat: not with non-negative attempts
(pop 1)
```

[Try it yourself](https://compsys-tools.ens-lyon.fr/z3/index.php) in Z3.

## Closing thoughts

In this post, we modelled function calls, return value origins and numerical bounds. We can also model the order and frequency of operations, the possible states of a resource, whether sensitive data can reach a logger, or whether our code can satisfy the preconditions of a CVE in a dependency.

Things get considerably harder once we introduce loops, recursion, concurrency, external systems or unbounded state, and some properties of arbitrary programs are undecidable.

Be careful what you ask for, though. I'll leave it as an exercise to the reader to prove that this function returns for every positive `n`:

```python
def normalize(n: int) -> int:
    while n != 1:
        n = n // 2 if n % 2 == 0 else 3 * n + 1
    return n
```
