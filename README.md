# Python-Security-Toolkit
A desktop password security utility built in Python with `tkinter` to evaluate the strength of a password, to check for commonly used passwords, and generate random passwords/passphrases.

## Features

-*Password Strength Tester*: Calculates entropy of a password using character pool based entropy. It classifies strength tiers by going from **Very Weak** up to **Overkill**, estimates brute force cracking time and offers to generate a password if 3 consecutive weak passwords are entered.

-*Common Password Check*: Checks entered passwords (not case sensitive) against `commonpasswords.txt` with a progress bar.

-*Export Results*: Allows the user to append all of the strength statistics (entropy, character pool, crack time, timestamp recorded etc) to a file named `results.txt`

-*Password generator*: Uses Python's `secrets` module to generate random passwords between 10 - 30 characters, with one click clipboard copying.

-*Passphrase generator*: Generates hyphen connected passphrases between 3 - 10 words using `secrets` and a built in word list, also with one click clipboard copying.
