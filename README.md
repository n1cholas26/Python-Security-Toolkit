# Python-Security-Toolkit
A desktop password security utility built in Python with `tkinter` to evaluate the strength of a password, to check for commonly used passwords, and generate random passwords/passphrases.

## Features

-*Password Strength Tester*: Calculates entropy of a password using the Shannon entropy \(H = L \log_2(N)\) (in bits), where \(L\) is the password length and \(N\) is the size of the character pool. It classifies strength tiers by going from **Very Weak** up to **Overkill**, estimates brute force cracking time and offers to generate a password if 3 consecutive weak passwords are entered.
