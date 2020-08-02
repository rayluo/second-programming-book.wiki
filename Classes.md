Reading Materials
=================
* Read [chapter 9 "Classes" of Python Crash Course](https://learning.oreilly.com/library/view/python-crash-course/9781492071266/xhtml/ch09.xhtml#ch09)
* Read chapter 9 "Classes" of
[official Python tutorial](https://docs.python.org/3.8/tutorial/index.html)
* Discuss with your mentor.


What is a class and its instance?
=================================

<!--
Self-note:
OOP is in no doubt a significant advancement in programming history.
It is so advanced, that it is hard to introduce it in an entry level class.
Books cover what the syntax is, and perhaps how to use it. But hardly on why/when.

In particular, mentioning advanced OOP such as inheritance (or even polymorphism)
does not necessarily make it more approachable to beginners.
Because beginners never encounter a need for polymorphism or inheritance.
Not to mention, there will be a higher level topic as "composition over inheritance".
So we educators really should not preach (the superiority of) inheritance that much.

Also, `object` historically happens to be a confusing term even for OOP learners,
because it usually means `instance`, but some people also use it to mean `class`.
https://stackoverflow.com/a/2885485/728675
In my following write-up, I would tend to avoid such term.
-->

Each "type of thing" in real world can be considered as a **class**.
Each individual "thing" of such a type, is an **instance** of such a `class`.
For example, the generic Dog concept is a class.
A dog named "Toto" and a dog named "Snowy" are both instances of such a class.
The generic Car concept is another class.
A car named "Sienna" and a car named "Prius" are both instances of such a class.

> What is an object?
>
> An `instance` of a `class` is also known as an **object** of such `class`.
> In other words, `instance` == `object`.
>
> However, "object" itself can also be used in a more generic way,
> such that "Object-oriented programming (OOP)" is the overall term
> of the entire topic relevant to the content of this chapter.
>
> Such an ambiguity causes some people to mistakenly think "object" means "class".
> I mention such misconception here, so that when you read "object" in elsewhere,
> you would know you need to read the full context to understand
> whether that author mean to say "instance" or "class".


Attributes and methods
======================

`Class` has characteristics and behaviors

Characteristics of a class are called **attributes**.
They are usually named as nouns, such as: name, weight, color.
Different classes can have different attributes, of course.
For example, "Car" class could have a "seats" attribute, while "Dog" won't.
Different instances of same class have same set of attributes,
but their actual values are usually different per instance.
Say, Sienna has 7 seats, Prius has 5. Toto was black, and Snowy was white.

Behaviors of a class are called **methods**.
They are usually named as verbs, such as: move, eat.
Different classes can have different methods, of course: Dogs can eat, cars don't.
Different instances of same class would have same set of methods,
but their actual effects usually depend on - or apply to - their attributes.
For example, `Car` could have a carry() method to carry passengers up to its seats limit.
So, a Sienna can carry up to 7 people, while a Prius can carry up to 5.
Similarly, Toto could eat 1 pound of food which immediately adds to her weight,
not to Snowy's weight.

Let's see an example for its syntax.

```python
class Dog:  # This class will then become a generic type for all the Dog

    def __init__(  # This special name says this method is an initializer.
                   # It will be automatically called
                   # to initialize a newly-created empty instance
                   # in exact the way you write below in this initializer's body.

            self,  # The first parameter of each method is special.
                   # In fact, all methods will have a first parameter as `self`.

            name, color,  # These are normal parameters, as those in a function

            weight=10,  # Similar to functions, we can have default parameter

            ):  # This "unhappy face" is just the remaining of a method signature

        self.name = name  # Save this input value to the current instance's attribute
        self.color = color
        self.weight = weight

    # Method definition is mandatory
    def move(self):
        return "The " + self.color + " " + self.name + " walks away"

    def eat(self, amount):
        self.weight = self.weight + amount

    def check(self):
        return self.name + " now weights " + self.weight + "pounds"

    def bark(self):
        return "woof woof!"

snowy = Dog("Snowy", "white", weight=8)  # Use the class name as if a function,
                                         # and the parameters match __init__(...)
print(snowy.check())  # Prints "... 8 pounts"
print(snowy.move())  # Prints "The white Snowy walks away"
print(snowy.bark())  # Prints "woof woof!"

toto = Dog("Toto", "black")
print(toto.check())  # Print "... 10 pounds"
toto.eat(1)
print(toto.check())  # Print "... 11 pounds"
print(toto.move())  # Prints "The black Toto walks away"
print(toto.bark())  # Prints "woof woof!"
```


More on `__init__(self, ...)`
=============================

More observation on `__init__(self, ...)` (also known as an **initializer**):

* An initializer is only used to setup an otherwise-empty instance.
  It does not need to return anything.
  So you do not write a `return` inside the initializer.

* Generally speaking, an initializer should NOT call other methods of the same class,
  because other methods may not work BEFORE such instance has been fully initialized.

  ```python
  # This demonstrates the wrong way to initialize
  class Dog:
      def __init__(self, name, color, weight=10):
          self.bark()  # Although not recommended, this technically works because
                       # bark() happens to NOT require any other attribute.
          self.check()  # This would cause an error, unsurprisingly,
                        # because check() would access self.name and self.weight
                        # which are not yet defined so far.
          self.name = name
          self.color = color
          self.weight = weight

      # Other methods are the same as above
  ```

* The initializer can be defined as `__init__(self)` to NOT accept any input parameter.

  ```python
  class Cat:

      def __init__(self):  # So this initializer accepts no explicit parameter
          self.age = 0  # This defines an attribute with a beginning value for all cats.
               # Each cat will automatically MAKE A COPY of this value as THEIR OWN

      def tell(self):
          return f"I am {self.age} year(s) old"

      def grow(self):
          self.age = self.age + 1

  tom = Cat()  # Still use the class name as if it is a function,
               # but no parameter can be accepted this time.
  print(tom.tell())  # Prints "I am 0 year(s) old"
  tom.grow()
  print(tom.tell())  # Prints "I am 1 year(s) old"

  kitty = Cat()
  print(kitty.tell())  # Prints "I am 0 year(s) old"

  # So each instance has different age.
  ```

* If an attribute should always have same value across all the instances,
  we call it a **constant**.
  Constant can be conveniently defined outside of an initializer,
  and conventionally be named with ALL CAPITAL letters.
  In such case, you may omit the initializer definition,
  while still initialize it in the same way.

  ```python
  class Duck:

      SOUND = "quack"

      def speak(self):
          return self.SOUND + " " + self.SOUND

  donald = Duck()
  print(donald.speak())  # Prints "quack quack"

  huey = Duck()
  print(huey.speak())  # Prints "quack quack"
  ```

  Technically speaking, each instance still has their own different sound,
  it is just that those sound value happen to be the same,
  so we consider them as ONE constant.
  But a naughty instance could choose to break this rule.

  ```python
  # Continue with the last example
  huey.SOUND = "meow meow"
  print(huey.speak())  # Prints "meow meow"
  print(donald.speak())  # It is NOT affected. It still prints "quack quack".
  ```

  In the example above, we demonstrated that it is possible,
  but you are NOT recommended to write your program this way.
  If an attribute is not mean to be a constant,
  please initialize it inside `__init__(self, ...)`.


Why/When do we want to use classes?
===================================

So far, we introduced classes with attributes AND methods.
For the sake of discussion, what if either methods or attributes were missing?

* Technically, a class could have only attributes and no method:

    ```python
    class Dog:
        def __init__(self, name, color, weight):
            self.name = name
            self.color = color
            self.weight = weight
    toto = Dog("Toto", "black", 8)
    snowy = Dog("Snowy", "white", 10)
    ```

  But then we wouldn't bother to use class,
  we would simply use a dict to hold those attributes.  Such as:

    ```python
    toto = {"name": "Toto", "color": "black", "weight": 8}
    snowy = {"name": "Snowy", "color": "white", "weight": 10}
    ```

    (In fact, the attributes of a class are internally stored inside a dict.)

* A class could also have only methods (and possibly some constants)
  and NO mutable attribute, See our `Duck` example above.
  But then we could simply use a bunch of functions defined inside one module.

    ```python
    # Inside a file named duck.py
    SOUND = "quack quack"

    def speak():
        return SOUND
    ```

The two experiments above bring us to an important understanding:
a class would be most meaningful when both its attributes and methods are utilized.

In general, if you have some data, and some operations which use such data as input
and/or generates output back to those data,
it is probably better to group such "data + operations" inside one class:
data as attributes, and operations as methods.

* Example 1: All the Python data structures are actually classes,
which provide many methods useful to such data structure. For example,
list has `append(...)`, `extend(...)`, `insert(...)`, `pop(...)`, etc.,
and dict has `get(...)`, `keys(...)`, `values(...)`, `update(...)`, etc..
Should they NOT be methods of such class, they would then be designed as
a bunch of functions which needs at least one more parameter of that data structure,
and then modify such data structure by making "side effect". Like this:

```python
def append(given_list, item):
    """Append item to the end of the given_list.

    This function will be designed to return None
    to remind that it works by making side effect i.e. modifying the input list.
    """
    pass

a_list = [1, 2, 3]
append(a_list, 4)
assert a_list == [1, 2, 3, 4]
```

That is not as cool or natural as design the list to have its own `append()` method.

```python
a_list = [1, 2, 3]
a_list.append(4)
assert a_list == [1, 2, 3, 4]
```

* Example 2: When multiple initial parameters are needed by many methods.
It would become more obvious if the class instance needs multiple initial parameters.
For example, our firsts `class Dog` example above needs up to 3 initial parameters,
and its `move()` and `check()` methods needs no parameter but just access such attributes.
It would become too troublesome to define `move()` and `check()` as functions like this:

```python
def move(name, color):
    return f"The {color} {name} walks away"
def check(name, color, weight):
    return f"The {color} {name} weights {weight} pounds"
```

* Example 3: When a method has to modify attributes.

  It is OK for a method to modify the attributes when it makes sense.
  Sometimes, this "side effect" is even expected,
  when an instance of a class needs to remember its state anyway.

```python
class Counter:
    def __init__(self, begin=5):
        self.value = begin
    def count_down(self):
        if self.value > 0:
            self.value = self.value - 1
        else:
            print("Blast off!")

rocket = Counter(3)
rocket.count_down()
rocket.count_down()
rocket.count_down()
```

(That being said, it is still better if a method does not have side effect at all.
A method without side effect would still be easier to maintain than those have.)

This section is written to give you some concrete examples on
why and when class can be used.
So far, the description is based on normal scenarios
which you could theoretically still choose to not use class.

There are also other scenarios that using class becomes necessary,
when we need to use class's another two unique functionality:
Inheritance and Polymorphism. We will save these topics at a later time.


<!--
TODO: This is an very advanced topic.

Composition over Inheritance
----------------------------

The example.

-->
