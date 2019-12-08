`## @package pyexample`
  `#  Documentation for this module.`
  `#`
  `#  Details Description`

  `Documentation for a class.`
  `#`
  `#  Brief Description for Math class.`
  `class Math:`
    
    `## __init__ is the constructor for a class.`
    `## The self parameter refers to the instance of the object`
    `def__init__(self)`
    `## Print that this is a constructor.`
     `print("constructor")`
    
    `## Documentation for  Prime Number Checking`
    `## @param prime is boolean return type. `
    `def primeNum(n):`
    `## Checking condition that the number must be greater than one.`
    `if n > 1:`
    `## start a loop from 2 to n divided by 2`
        `for i in range(2, n // 2):`
    `## check (n), which is divisible by i and result must be 0. A prime number's remainder never be zero`
            `if (n % i) == 0:`
    `## if the result is 0, the number is not a prime number. `
                `return False`
    `## if the result is not 0, the for loop complete his action.`
        `else:`
            `return True`
    `## the number is a prime number.`
    `else:`
        `return True`

 
    `## Documentation for a method called maxNum.`
    `# @param arr is an array of integers and`
    `# @param n is the size of the array.`
    `def maxNum(arr,n): `
    `## Initializing that the index of array is 0.`
        `max = arr[0] `
    `## take an array and array size, traverse them from second`
        `for i in range(1, n): `
    `## Compare each element with the maximum element`
            `if arr[i] > max: `
    `## Current maximum number in the array`
               `max = arr[i] `
    `## Return the value of the maximum element.`
        `return max`
