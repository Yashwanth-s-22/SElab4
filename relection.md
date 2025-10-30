 1.Which issues were the easiest to fix, and which were the hardest? Why?
•	Easiest:
The simplest fixes were removing the insecure eval() function and correcting the except: block. Both changes were straightforward because the tools (Bandit and Pylint) clearly identified the issue and suggested precise solutions.
•	Hardest:
The most challenging fixes were renaming all functions to follow snake_case and updating every internal call. This required checking all references carefully to prevent breaking the program. Adding detailed docstrings and adjusting logging formatting also took extra attention to meet Pylint’s stylistic requirements.
________________________________________
2.Did the static analysis tools report any false positives? If so, describe one example.
No major false positives were reported.
However, Pylint warned about the use of the global statement in the load_data() function. In this specific case, the global variable was necessary to maintain shared inventory data, so this warning wasn’t actually a problem — it was contextually acceptable rather than a real issue.
________________________________________
3.How would you integrate static analysis tools into your actual software development workflow?
•	Integrate Pylint, Flake8, and Bandit into a Continuous Integration (CI) pipeline (e.g., GitHub Actions).
•	Each code commit or pull request should automatically trigger these tools to check for quality, style, and security issues before merging.
•	Additionally, configure a pre-commit hook so developers run static checks locally before pushing code.
•	This ensures consistent enforcement of coding standards and prevents regressions early in the development cycle.
________________________________________
4.What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?
•	The code became cleaner and more consistent, with all functions following PEP 8 naming conventions.
•	Security risks were removed — particularly from eval() and broad exception handling.
•	The addition of docstrings and logging improved readability and traceability.
•	Using context managers for file handling made the code more robust and safer against runtime errors.
•	Overall, the Pylint score improved from 4.8/10 to 9.8/10, demonstrating a significant enhancement in maintainability and reliability.
