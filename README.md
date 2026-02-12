# CSCI124-CH08-LAB
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik  
## CH08PE16 Instructions  
** (Pick 5 Lotto)**| Write a program to simulate a pick-5 lottery game. Your program should generate and store 5 distinct numbers between 1 and 9 (inclusive) into an array. The program prompts the user to enter five distinct between 1 and 9 and stores the number into another array. The program then compares and determines whether the two arrays are identical. If the two arrays are identical, then the user wins the game; otherwise the program outputs the number of matching digits and their position in the array.

Your program must contain a function that randomly generates the pick-5 lottery numbers. Also, in your program, include the function sequential search to determine if a lottery number generated has already been generated.  

**Note:  There are NO Autograder tests for this one.  Your teacher will manually grade your work.  Sample runs are included below for your reference.**  

### CH08PE16 Sample Run #1  
```
To play the Pick-5 game, enter five numbers  bewteen 1 and 9 (inclusive): 2 4 6 8 1  

Players's number matched with the Pick-5 numbers at poistion: 3, 
You matched only 1 numbers.
The winning numbers are: 1, 6, 2, 8, 9, 
```

### CH08PE16 Sample Run #2  
```
To play the Pick-5 game, enter five numbers  bewteen 1 and 9 (inclusive): 9 2 7 4 6    

Players's number matched with the Pick-5 numbers at poistion: 0, 3, 
You matched only 2 numbers.
The winning numbers are: 9, 3, 2, 4, 7, 
```

## CH08PE22 Instructions  
A positive integer `m` is called **composite** if `m = ab`, where `a` and `b` are positive integers such that a &#8800; 1 and b &#8800; 1. 

If `m` is composite, then `m` can be written as a product of prime numbers. Let `m` be an integer such that `2 ≤ m ≤ 100,000,000.`  If the integer entered is not within this range, continually prompt the user for an integer until one is provided. 

Modify the program in _Exercise 21_ so that if `m` is not prime, the program outputs `m` as a product of prime numbers. 

Code from *Exercise 21* has been included for you. 

Two examples of the program are shown below: 
```text
Enter an integer between 2 and 100,000,000: 22222

22222 is not a prime number.
22222 = 2 * 41 * 271
```

```
Enter an integer between 2 and 100,000,000: 11

11 is a prime number.
```  
### CH08PE22 Test 1  
**Input:**  
8675309  
**Output:**  
8675309 is a prime number.  

### CH08PE22 Test 2  
**Input:**  
32400   
**Output:**  
32400 is not a prime number.  
32400 = 2 * 2 * 2 * 2 * 3 * 3 * 3 * 3 * 5 * 5  

### CH08PE22 Test 3  
**Input:**  
510510  
**Output:**  
510510 is not a prime number.  
510510 = 2 * 3 * 5 * 7 * 11 * 13 * 17  