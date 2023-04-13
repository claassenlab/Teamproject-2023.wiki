A brainstorming what we need to discuss in a team meeting before starting the first sprint. Feel free to add and edit.

Sprint board
* TODO, Reopened, In Progress, Awaiting Review, In Review, Done

Sprint length
* 3 weeks

Strategy for estimating the effort of tasks (e. g. planning poker)
* No planning poker

Standards for issues and pull requests (sections, length of text, labels)
* Link issues and PRs, what?, why?, tests?, additional information?
* Labels: e. g. bug, improvement, feature, refactoring

Branching strategy
* main branch, new branch for every task, merge often

Commit granularity
* smaller commits
* commit message: "label #issue-number: short description"

Security settings (lock main branch)
* lock main branch!

Naming conventions
* find document for Python

Documentation strategies
* comment everything which is not trivial (not too much) -> why?
* find a way to generate external documentation from source code
* IDE should show function description when hovering

Local testing
* automated tests using examples and edge cases
* regression testing (if you find a bug, solve it and write a test for it)

Formatting
* important -> auto-formatting

CI (linting, code quality standards, automatic testing and formatting, ...)
* test right formatting
* sanity checks (does the code compile?)
* always code well

Reviewing (Definition of Done)
* if you have time -> review!
* if (task.cookies > hard_task_cookie_border) reviewers = 2 else reviewers = 1
* code compiles, was tested, was formatted, was refactored, task was approved (twice), merge -> done
* criticize everything which is not perfect (especially functional issues)

Merging
* if PR was approved (twice)

Whether SM and PO are also programming
* Yes!