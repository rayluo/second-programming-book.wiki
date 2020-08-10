A type of puzzles that require lots of trial-and-error
======================================================


Combination Lock and Brute-Force
--------------------------------

This is a
[combination lock](https://en.m.wikipedia.org/wiki/Combination_lock).
If we want to unlock it but we do not know the secret code,
we'd have to be try every possible combination until it pops open.
The search needs to be performed in a systematic manner,
meaning each possible combination would be attempted once and ideally only once,
so that in the end we would always find its secret code,
without wasting effort on retrying bad code more than once.
Such an approach is named
[Brute-force search](https://en.m.wikipedia.org/wiki/Brute-force_search).

Brute-force is easy to understand and implement.

```python
def solve():  # To solve a combination lock with 3 discs
    for i in range(10):
        for j in range(10):
            for k in range(10):
                if is_solution(i, j, k):
                    return i, j, k
```

But it is too slow when the workload becomes too much to handle.
Imagine a combination lock with 30 discs, we need to attempt 10**30 times.
And it is also not scalable in terms of needing to implement 30-levels nested loops.


Backtracking
------------

Example: Exploring inside a maze.

Example: Suppose the 3-disc combination lock accepts any code that:
(1) the sum of each digit is less than or equal to 15;
(2) the number represented by the 3 discs can be divided by 7;

When a partial exploration becomes clear that it would not reach to a solution,
backtracking can abort early, thus saves lots of time.

But the nested-loops implementation style is still not scalable.


What is Recursion?
------------------

Video course (The first 2 sections are good enough for knowing the concept):
https://realpython.com/courses/thinking-recursively-python/

And corresponding full tutorial (You do not have to finish all, for now):
https://realpython.com/python-thinking-recursively/


Solve Combination Lock by Recursion
-----------------------------------

The combination lock algorithm can naturally be represended in a recursive way.

(Exercise not currently shown in this section. Do it with your mentor in-person.)


8 Queens puzzle
---------------

[8 Queens](https://en.m.wikipedia.org/wiki/Eight_queens_puzzle)

(Exercise not currently shown in this section. Do it with your mentor in-person.)


Knight's Tour
-------------

[Kinght Tour](https://en.m.wikipedia.org/wiki/Knight%27s_tour)

(Exercise not currently shown in this section. Do it with your mentor in-person.)

