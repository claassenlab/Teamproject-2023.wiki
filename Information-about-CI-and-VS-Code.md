The initial CI was set up. There are a few important things to note when working on programming tasks.

### VS Code extensions
I propose that we all use these two extensions from Microsoft:
- `ms-python.python`
- `ms-python.autopep8`

Make sure to read the extension guides so that you are able to work with them in an efficient way (e. g. by defining shortcuts etc.). It is very important that you are able to
- format your code using `autopep8`. You can also enable formatting on save (see extension description).
- run the tests inside the `tests` directory. Configure the tests by following the extension description of the `Python` extension.

### CI
The linter `flake8` will check every PR with target `main`. If there are files which are not well formatted, the checks will fail and merging is not possible. Therefore, make sure to always format your code using `autopep8` or do this automatically on save. The linter also detects other code quality issues. There is also an extension for VS Code which allows you to see the linter issues when programming, but at least for me this does not work (yet).

In addition, all test files in the `tests` folder will be run by `pytest`. For that, it is absolutely necessary that every file and every function inside this folder starts with `test...`. Otherwise, the checks probably fail.

### Tests
Make sure to create tests frequently, not only for values, but also for checking the robustness and compilation of the program. Create your own files and functions to keep the project structured and name them `test...`.
