- [General Information](#general-information)
- [Formatting](#formatting)
- [Comments](#comments)
  * [Documentation Strings](#documentation-strings)
  * [Best Practices](#best-practices)
- [Naming Conventions](#naming-conventions)
  * [Classes](#classes)
  * [Variables and Functions/Methods](#variables-and-functions-methods)

# General Information

When writing Python code, the Python Enhancement Proposals Style Guide (PEP 8) should be followed, focusing on the aspects described below. Details and best practices can be found in the official [PEP 8 Document](https://www.python.org/dev/peps/pep-0008/).

Regarding the use of coding conventions, we are following the advice given in the introductory sections of said document:

> A style guide is about consistency. Consistency with this style guide is important. Consistency within a project is more important. Consistency within one module or function is the most important. 
>
> However, know when to be inconsistent -- sometimes style guide recommendations just aren't applicable. When in doubt, use your best judgment. Look at other examples and decide what looks best.


# Formatting

* **Intendation:** 
    * 4 spaces
* **Maximum Line Length:**
    * 120 characters (instead of PEPs recommended 79 characters)
* **Blank Lines:** 
    * surround top-level function and class definitions with two blank lines
    * surround method definitions inside a class by a single blank line
    * extra blank lines may be used to separate groups of related functions or code blocks


# Comments

## Documentation Strings

Documentation strings are mandatory for classes and public methods, and should summarize their key use in a few sentences. 

```
class ExampleClass:
    """Class that provides an example on how to write documentation strings."""
```

## Best Practices

* Comments that contradict the code are worse than no comments. Always keep comments up-to-date when the code changes
* Use inline comments sparingly to explain non-trivial code sections or statements


# Naming Conventions

## Classes

Class names follow the camel case notation, starting with a capital letter (e.g. `LoggerFactory`, `Scraper`).

Scraper for indiviual websites should contain the name of the targeted website, even if this name is in German (e.g. `WeltwaertsScraper` for the site weltwaerts.de).


## Variables and Functions/Methods

Variable and function/method names should be lowercase, with words separated by underscores as necessary (e.g. `add_urls`).

"Private" methods and instance variables use one leading underscore, as stated in the python documentation on [classes](https://docs.python.org/3.8/tutorial/classes.html#private-variables):


> "Private" instance variables that cannot be accessed except from inside an object don't exist in Python. However, there is a convention that is followed by most Python code: a name prefixed with an underscore (e.g. `_spam`) should be treated as a non-public part of the API (whether it is a function, a method or a data member).
