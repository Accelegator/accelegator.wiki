# Branch naming
To resolve an issue, create a issue branch off of master that abides by the naming convention: `feature/i-<issue number>-<short>-<issue>-<title>`. Ex. `feature/i-4-args-parse-logging-config`.

If you would like to branch off of an issue, simply name the branch `i-<issue number>/<short>-<task>-<title>`. Ex. `i-4/creating-parser`.

**Use hyphens, not underscores.**

# Definition of done
Code that is done and ready to request to be merged into master via a pull request must be tested and make appropriate use of logging. That is, functions should be accompanied by test cases when possible and logging should by including the following code in each file:
``` 
TO DO
```