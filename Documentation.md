
# _**DOCUMENTATION**_

In software engineering Documentation is written text or illustration that accompanies computer software or is embedded in the source code. The documentation either explains how the software operates or how to use it, and may mean different things to people in different roles.

   Here,we are going to use Doxygen and XML tool for Documentation.

## **Doxygen**

**Generate documentation from source code**

Doxygen is the de facto standard tool for generating documentation from annotated C++ sources, but it also supports other popular programming languages such as C, Objective-C, C#, PHP, Java, Python, IDL (Corba, Microsoft, and UNO/OpenOffice flavors), Fortran, VHDL, Tcl, and to some extent D.

**Doxygen can help in three ways:**

    1.It can generate an on-line documentation browser (in HTML) and/or an off-line reference manual
from a set of documented source files. There is also support for generating output in RTF (MS-Word), PostScript, 
hyperlinked PDF, compressed HTML, and Unix man pages. The documentation is extracted directly from the sources, which               makes it much easier to keep the documentation consistent with the source code.

   2. We can configure doxygen to extract the code structure from undocumented source files. This is very useful to quickly find the way in large source distributions. Doxygen can also visualize the relations between the various elements by means of include dependency graphs, inheritance diagrams, and collaboration diagrams, which are all generated automatically.

   3. We can also use doxygen for creating normal documentation.

Documentation for Prime Number and Maximum Number:- 

  ## @package pyexample
  #  Documentation for this module.
  #
  #  Details Description

  Documentation for a class.
  #
  #  Brief Description for Math class.
  class Math:
    
    ## __init__ is the constructor for a class.
    ## The self parameter refers to the instance of the object
    def__init__(self)
    ## Print that this is a constructor.
     print("constructor")
    
    ## Documentation for  Prime Number Checking
    ## @param prime is boolean return type. 
    def primeNum(n):
    ## Checking condition that the number must be greater than one.
    if n > 1:
    ## start a loop from 2 to n divided by 2
        for i in range(2, n // 2):
    ## check (n), which is divisible by i and result must be 0. A prime number's remainder never be zero
            if (n % i) == 0:
    ## if the result is 0, the number is not a prime number. 
                return False
    ## if the result is not 0, the for loop complete his action.
        else:
            return True
    ## the number is a prime number.
    else:
        return True

 
    ## Documentation for a method called maxNum.
    # @param arr is an array of integers and
    # @param n is the size of the array.
    def maxNum(arr,n): 
    ## Initializing that the index of array is 0.
        max = arr[0] 
    ## take an array and array size, traverse them from second
        for i in range(1, n): 
    ## Compare each element with the maximum element
            if arr[i] > max: 
    ## Current maximum number in the array
               max = arr[i] 
    ## Return the value of the maximum element.
        return max


 


