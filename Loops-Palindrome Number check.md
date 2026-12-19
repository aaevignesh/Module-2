## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
         num = input("Enter a number: ")
         rev = ""
         
         for ch in num:
             rev = ch + rev
         
         print("Palindrome" if num == rev else "Not a palindrome")

## Output
         Enter a number: 121
         Palindrome
         
         Enter a number: 122
         Not a palindrome
## Result
Thus the python program that checks whether a given number is a **palindrome** using loops has been done and the output is verified.
