# Reading Materials

## Python official Tutorial

Read chapter 5 "Data Structures" of
[official Python tutorial](https://docs.python.org/3.6/tutorial/index.html)
and discuss with your mentor.

Although you already know some `List` knowledge already,
you must still read entire chapter 5 carefully.
It introduces advanced usage on `List`, and then teach you new data structures:
`Dictionary` (perhaps the most useful data structure), `Tuple`, `Set`.
You can still use our playground here to practice the content in this chapter.
(This workload should take you roughly 2 to 4 "programming lessons" to finish.)

## Alternative 1: Python Crash Course book

I recently discover a good book for learning Python:
[Python Crash Course](https://learning.oreilly.com/library/view/python-crash-course/9781492071266/)
If you have access to it, you can read its these chapters first:

- chapter 3 Introducing Lists
- chapter 4 Working with Lists
- chapter 6 Dictionaries

## Alternative 2: Python Crash Course video

This is a
[Python Crash Course video on Youtube by Brad Traversy](https://www.youtube.com/watch?v=JJmcL1N2KQs)
which covers many contents.
Today, we can focus on its: "Lists, Tuples & Sets, Dictionaries" parts only,
but feel free to go back to it in future when you are learning its other topics.

> Note:
>
> * There are timestamps linking to its each section in the video's description.
> * The author Brad previously used a different language named "Javascript",
>   so in this video he frequently compares Python with Javascript.
>   You can ignore those words,
>   when/if you are now just learning Python as your first language.


# Exercises

Once finishing this chapter, you will be able to handle most Python Exercises
you can find online, such as:

* https://www.practicepython.org/
* https://www.w3resource.com/python-exercises/dictionary/
* https://www.w3resource.com/python-exercises/list/

Go try as many as you can, and present your repl to your mentor for a code review.

> Code Review is a common practice among professional programmers.
> One of them presents the source code of his or her program,
> and other programmers share whether there are different solutions,
> therefore they help catching bugs, and also learn from each other.


# Summary: Mutable and Immutable data structures

By definition, items in a set must be unique. Keys in a dictionary also must be unique.
To make sure each different item in a set (or key in dict) would REMAIN unique,
only immutable data structures can be used as item in a set, or used as key in a dict.

The following table can give you clear idea on what data can be used inside a set,
or can be used as a key in a dict.

|              | Mutable | Immutable |
| ------------ | ------- | --------- |
| Iterable     | List    | Tuple     |
| Iterable     | Set     | frozenset |
| Iterable     | dict    |           |
| Iterable     |         | string    |
| ------------ | ------- | --------- |
| Not Iterable |         | integers  |
| Not Iterable |         | floats    |
| Not Iterable |         | True, False |
| Not Iterable |         | None      |

