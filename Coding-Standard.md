[Python Coding Standard](https://www.python.org/dev/peps/pep-0008/)

# Naming Conventions
### Names to Avoid
* Never use the characters 'l' (lowercase letter el), 'O' (uppercase letter oh), or 'I' (uppercase letter eye) as single character variable names.

### ASCII Compatibility
Identifiers used in the standard library must be ASCII compatible as described in the policy section of PEP 3131.

### Package and Module Names
Modules should have short, all-lowercase names. Underscores can be used in the module name if it improves readability. Python packages should also have short, all-lowercase names, although the use of underscores is discouraged.

### Class Names
Class names should normally use the  Pascal Casing convention.

The naming convention for functions may be used instead in cases where the interface is documented and used primarily as a callable.

### Type Variable Names
Names of type variables introduced in PEP 484 should normally use CapWords preferring short names: T, AnyStr, Num. It is recommended to add suffixes _co or _contra to the variables used to declare covariant or contravariant behavior correspondingly:

`from typing import TypeVar`

`VT_co = TypeVar('VT_co', covariant=True)`
`KT_contra = TypeVar('KT_contra', contravariant=True)`

### Exception Names
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix "Error" on your exception names (if the exception actually is an error).

### Global Variable Names
(Let's hope that these variables are meant for use inside one module only.) The conventions are about the same as those for functions.

Modules that are designed for use via from M import * should use the __all__ mechanism to prevent exporting globals, or use the older convention of prefixing such globals with an underscore (which you might want to do to indicate these globals are "module non-public").

### Function and Variable Names
Function names should be lowercase, with words separated by underscores as necessary to improve readability.

Variable names follow the same convention as function names.

mixedCase is allowed only in contexts where that's already the prevailing style (e.g. threading.py), to retain backwards compatibility.

### Function and Method Arguments
Always use `self` for the first argument to instance methods.

Always use `cls` for the first argument to class methods.

If a function argument's name clashes with a reserved keyword, it is generally better to append a single trailing underscore rather than use an abbreviation or spelling corruption. Thus class_ is better than clss. (Perhaps better is to avoid such clashes by using a synonym.)

### Method Names and Instance Variables
Use the function naming rules: lowercase with words separated by underscores as necessary to improve readability.

Use one leading underscore only for non-public methods and instance variables.

To avoid name clashes with subclasses, use two leading underscores to invoke Python's name mangling rules.

Python mangles these names with the class name: if class Foo has an attribute named __a, it cannot be accessed by Foo.__a. (An insistent user could still gain access by calling Foo._Foo__a.) Generally, double leading underscores should be used only to avoid name conflicts with attributes in classes designed to be subclassed.

### Constants
Constants are usually defined on a module level and written in all capital letters with underscores separating words. Examples include MAX_OVERFLOW and TOTAL.

### Indentation
Use 4 spaces per indentation level.

Continuation lines should align wrapped elements either vertically using Python's implicit line joining inside parentheses, brackets and braces, or using a hanging indent [7]. When using a hanging indent the following should be considered; there should be no arguments on the first line and further indentation should be used to clearly distinguish itself as a continuation line.

### Pet Peeves
 Avoid extraneous whitespace in the following situations:
  * Immediately inside parentheses, brackets or braces.
  * Between a trailing comma and a following close parenthesis.
  * Immediately before a comma, semicolon, or colon

# Comments
Comments that contradict the code are worse than no comments. Always make a priority of keeping the comments up-to-date when the code changes!

Comments should be complete sentences. The first word should be capitalized, unless it is an identifier that begins with a lower case letter (never alter the case of identifiers!).

Block comments generally consist of one or more paragraphs built out of complete sentences, with each sentence ending in a period.

You should use two spaces after a sentence-ending period in multi- sentence comments, except after the final sentence.

When writing English, follow Strunk and White.

Python coders from non-English speaking countries: please write your comments in English, unless you are 120% sure that the code will never be read by people who don't speak your language.

### Block Comments
Block comments generally apply to some (or all) code that follows them, and are indented to the same level as that code. Each line of a block comment starts with a # and a single space (unless it is indented text inside the comment).

Paragraphs inside a block comment are separated by a line containing a single #.

### Inline Comments
Use inline comments sparingly.

An inline comment is a comment on the same line as a statement. Inline comments should be separated by at least two spaces from the statement. They should start with a # and a single space.

Inline comments are unnecessary and in fact distracting if they state the obvious. 



### Designing for Inheritance
Always decide whether a class's methods and instance variables (collectively: "attributes") should be public or non-public. If in doubt, choose non-public; it's easier to make it public later than to make a public attribute non-public.

Public attributes are those that you expect unrelated clients of your class to use, with your commitment to avoid backwards incompatible changes. Non-public attributes are those that are not intended to be used by third parties; you make no guarantees that non-public attributes won't change or even be removed.

We don't use the term "private" here, since no attribute is really private in Python (without a generally unnecessary amount of work).

Another category of attributes are those that are part of the "subclass API" (often called "protected" in other languages). Some classes are designed to be inherited from, either to extend or modify aspects of the class's behavior. When designing such a class, take care to make explicit decisions about which attributes are public, which are part of the subclass API, and which are truly only to be used by your base class.

With this in mind, here are the Pythonic guidelines:

* Public attributes should have no leading underscores.

* If your public attribute name collides with a reserved keyword, append a single trailing underscore to your attribute name. This is preferable to an abbreviation or corrupted spelling. (However, notwithstanding this rule, 'cls' is the preferred spelling for any variable or argument which is known to be a class, especially the first argument to a class method.)

   Note 1: See the argument name recommendation above for class methods.

* For simple public data attributes, it is best to expose just the attribute name, without complicated accessor/mutator methods. Keep in mind that Python provides an easy path to future enhancement, should you find that a simple data attribute needs to grow functional behavior. In that case, use properties to hide functional implementation behind simple data attribute access syntax.

   Note 1: Properties only work on new-style classes.

   Note 2: Try to keep the functional behavior side-effect free, although side-effects such as caching are generally fine.

   Note 3: Avoid using properties for computationally expensive operations; the attribute notation makes the caller 
           believe that access is (relatively) cheap.

* If your class is intended to be subclassed, and you have attributes that you do not want subclasses to use, consider naming them with double leading underscores and no trailing underscores. This invokes Python's name mangling algorithm, where the name of the class is mangled into the attribute name. This helps avoid attribute name collisions should subclasses inadvertently contain attributes with the same name.

   Note 1: Note that only the simple class name is used in the mangled name, so if a subclass chooses both the same class 
           name and attribute name, you can still get name collisions.

   Note 2: Name mangling can make certain uses, such as debugging and __getattr__(), less convenient. However the name 
           mangling algorithm is well documented and easy to perform manually.

   Note 3: Not everyone likes name mangling. Try to balance the need to avoid accidental name clashes with potential use 
           by advanced callers.

# Programming Recommendations
* Code should be written in a way that does not disadvantage other implementations of Python (PyPy, Jython, IronPython, 
  Cython, Psyco, and such).

   For example, do not rely on CPython's efficient implementation of in-place string concatenation for statements in the 
   form a += b or a = a + b. This optimization is fragile even in CPython (it only works for some types) and isn't present 
   at all in implementations that don't use refcounting. In performance sensitive parts of the library, the ''.join() form 
   should be used instead. This will ensure that concatenation occurs in linear time across various implementations.

* Comparisons to singletons like None should always be done with is or is not, never the equality operators.

  Also, beware of writing if x when you really mean if x is not None -- e.g. when testing whether a variable or argument 
  that defaults to None was set to some other value. The other value might have a type (such as a container) that could be 
  false in a boolean context!

* Use is not operator rather than not ... is. While both expressions are functionally identical, the former is more 
  readable and preferred.

  Yes:
  `if foo is not None:`

  No:
  `if not foo is None:`

* When implementing ordering operations with rich comparisons, it is best to implement all six operations (__eq__, __ne__, 
  __lt__, __le__, __gt__, __ge__) rather than relying on other code to only exercise a particular comparison.

  To minimize the effort involved, the functools.total_ordering() decorator provides a tool to generate missing comparison 
  methods.

   PEP 207 indicates that reflexivity rules are assumed by Python. Thus, the interpreter may swap y > x with x < y, y >= x 
   with x <= y, and may swap the arguments of x == y and x != y. The sort() and min() operations are guaranteed to use the 
   < operator and the max() function uses the > operator. However, it is best to implement all six operations so that 
   confusion doesn't arise in other contexts.

* Always use a def statement instead of an assignment statement that binds a lambda expression directly to an identifier.

  Yes:
  `def f(x): return 2*x`

  No:
  `f = lambda x: 2*x`

  The first form means that the name of the resulting function object is specifically 'f' instead of the generic 
  '<lambda>'. This is more useful for tracebacks and string representations in general. The use of the assignment 
  statement eliminates the sole benefit a lambda expression can offer over an explicit def statement (i.e. that it can be 
  embedded inside a larger expression)

* Derive exceptions from Exception rather than BaseException. Direct inheritance from BaseException is reserved for 
  exceptions where catching them is almost always the wrong thing to do.

  Design exception hierarchies based on the distinctions that code catching the exceptions is likely to need, rather than 
  the locations where the exceptions are raised. Aim to answer the question "What went wrong?" programmatically, rather 
  than only stating that "A problem occurred" (see PEP 3151 for an example of this lesson being learned for the builtin 
  exception hierarchy)

  Class naming conventions apply here, although you should add the suffix "Error" to your exception classes if the 
  exception is an error. Non-error exceptions that are used for non-local flow control or other forms of signaling need no 
  special suffix.

* Use exception chaining appropriately. In Python 3, "raise X from Y" should be used to indicate explicit replacement 
  without losing the original traceback.

  When deliberately replacing an inner exception (using "raise X" in Python 2 or "raise X from None" in Python 3.3+), 
  ensure that relevant details are transferred to the new exception (such as preserving the attribute name when converting 
  KeyError to AttributeError, or embedding the text of the original exception in the new exception message).

  When raising an exception in Python 2, use raise ValueError('message') instead of the older form raise ValueError, 
  'message'.

  The latter form is not legal Python 3 syntax.

  The paren-using form also means that when the exception arguments are long or include string formatting, you don't need 
  to use line continuation characters thanks to the containing parentheses.

* When catching exceptions, mention specific exceptions whenever possible instead of using a bare `except:` clause:

  `try:`
      `import platform_specific_module`
  `except ImportError:`
      `platform_specific_module = None`

A good rule of thumb is to limit use of bare 'except' clauses to two cases:

  1. If the exception handler will be printing out or logging the traceback; at least the user will be aware that an error 
     has occurred.
  2. If the code needs to do some cleanup work, but then lets the exception propagate upwards with raise. try...finally 
     can be a better way to handle this case.

* When catching operating system errors, prefer the explicit exception hierarchy introduced in Python 3.3 over 
  introspection of errno values.

* Additionally, for all try/except clauses, limit the try clause to the absolute minimum amount of code necessary. Again, 
  this avoids masking bugs.

  Yes:

     `try:`
         `value = collection[key]`
     `except KeyError:`
         `return key_not_found(key)`
     `else:`
         `return handle_value(value)`
  No:

    `try:`
        `# Too broad!`
        `return handle_value(collection[key])`
     `except KeyError:`
         `# Will also catch KeyError raised by handle_value()`
         `return key_not_found(key)`

* When a resource is local to a particular section of code, use a with statement to ensure it is cleaned up promptly and 
  reliably after use. A try/finally statement is also acceptable.

* Context managers should be invoked through separate functions or methods whenever they do something other than acquire 
  and release resources.

  Yes:
     `with conn.begin_transaction():`
       `do_stuff_in_transaction(conn)`
  No:
     `with conn:`
       `do_stuff_in_transaction(conn)`

* Be consistent in return statements. Either all return statements in a function should return an expression, or none of 
  them should. If any return statement returns an expression, any return statements where no value is returned should 
  explicitly state this as return None, and an explicit return statement should be present at the end of the function (if 
  reachable).

  Yes:

    ` def foo(x):`
          `if x >= 0:`
            `return math.sqrt(x)`
          `else:`
            `return None`

     `def bar(x):`
          `if x < 0:`
            `return None`
          `return math.sqrt(x)`
  No:
     `def foo(x):`
           `if x >= 0:`
             `return math.sqrt(x)`

     `def bar(x):`
           `if x < 0:`
             `return`
           `return math.sqrt(x)`

* Use string methods instead of the string module.

* Use `''.startswith()` and `''.endswith()` instead of string slicing to check for prefixes or suffixes.

  startswith() and endswith() are cleaner and less error prone:

  Yes: `if foo.startswith('bar'):`
  No:  `if foo[:3] == 'bar':`
* Object type comparisons should always use `isinstance() `instead of comparing types directly.

  Yes: `if isinstance(obj, int):`
  No:  `if type(obj) is type(1):`
  
  When checking if an object is a string, keep in mind that it might be a unicode string too! In Python 2, str and unicode 
  have a common base class, basestring, so you can do:

      `if isinstance(obj, basestring):`

* For sequences, (strings, lists, tuples), use the fact that empty sequences are false.

  Yes: `if not seq:`
       `if seq:`

  No:  `if len(seq):`
       `if not len(seq):`

* Don't write string literals that rely on significant trailing whitespace. Such trailing whitespace is visually 
 indistinguishable and some editors (or more recently, reindent.py) will trim them.

* Don't compare boolean values to True or False using ==.

  Yes:   `if greeting:`
  No:    `if greeting == True:`
  Worse: `if greeting is True:`

* Use of the flow control statements return/break/continue within the finally suite of a try...finally, where the flow 
  control statement would jump outside the finally suite, is discouraged. This is because such statements will implicitly 
  cancel any active exception that is propagating through the finally suite.

  No:
    `def foo():`
        `try:`
            `1 / 0`
        `finally:`
            `return 42`