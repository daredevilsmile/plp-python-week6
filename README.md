

\# Week 6 Assignment – Error Handling



\## Files



\- `safe\_tools.py` – Contains three safe functions using try and except to handle division by zero, invalid number conversion, and missing dictionary keys.

\- `README.md` – Provides the assignment information and explains Python error handling.



\## Why can the if check not catch abc on its own?



An if statement can check conditions, but it cannot automatically catch errors that happen when Python converts text into an integer. When `int("abc")` is executed, Python raises a ValueError. We use try and except to catch this error and prevent the program from crashing.



