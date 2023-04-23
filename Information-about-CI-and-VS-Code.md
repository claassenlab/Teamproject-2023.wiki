The initial CI was set up. There are a few important things to note when working on programming tasks.

### VS Code extensions
I propose that we all use these two extensions from Microsoft:
- `ms-python.python`
- `ms-python.autopep8`

Make sure to read the extension guides so that you are able to work with them in an efficient way (e. g. by defining shortcuts etc.). It is very important that you are able to
- format your code using `autopep8`. You should set it as your default formatter and enable formatting on save. For doing that, press `Ctrl + Shift + P`, type `user settings`, click on `Open User Settings (JSON)` and add these lines (from the extension description):

![grafik](https://user-images.githubusercontent.com/116208721/233840758-747d5df0-9393-4775-9e05-9ab69e020c2d.png)

- enable the linter `flake8` so that your local linter matches the CI linter. Do that by pressing `Ctrl + Shift + P`, type `select linter` and choose `flake8`. Please note that you always have to save the file before the linter realizes the changes you've made.

- run the tests inside the `tests` directory with `pytest`. Configure the tests by following the extension description of the `Python` extension.

### CI
The linter `flake8` will check every PR with target `main`. If there are files which are not well formatted, the checks will fail and merging is not possible. Therefore, make sure to always format your code using `autopep8` and do this automatically on save. The linter also detects other code quality issues.

In addition, all test files in the `tests` folder will be run by `pytest`. For that, it is absolutely necessary that every file and every function inside this folder starts with `test...`. Otherwise, the checks probably fail.

### Tests
Make sure to create tests frequently, not only for values, but also for checking the robustness and compilation of the program. Create your own files and functions to keep the project structured and name them `test...`.

### .gitignore
Please only add the relevant files to the staging area and commit only them. If there are folders and files which are created by the IDE or which are irrelevant for the public repository, do not commit them. Edit the `.gitignore` file so that git ignores them.
