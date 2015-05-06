# Contributing to `libpll`

We are always glad to receive suggestions and ideas on how to improve or extend `libpll`. We are also grateful for any code you contribute to the project, in case you decide to do so. When contributing code please make absolutely sure you follow the rules in the next couple of sections.

## Coding style

Adopt the coding style of the project. We understand you may have your own coding style with which you are familiar and happy, but mixing coding styles in one project may turn the code into a large mess. Therefore, we require that a single coding style is used within the `libpll` project. Some rules that **must** be followed:

* Opening brackets **always** go to a new line, and are the only character on that new line. Same applies for closing brackets.
* Indentation inside a scope is always two characters.
* Never ever ever use tabs! We hate tabs! Set your editor to expand tabs to spaces. If you use [vim](http://www.vim.org) the command is `set expandtab`

## Pushing to the repository

We want `libpll` to be the holy grail of the  likelihood function. Stable and correct code at all times. The only tool you can rely on that will compute your likelihood correctly. To be sure that the universe doesn't explode tomorrow. Therefore, the level of pedantism is maximized. Commit only when you are absolutely sure that your changes fulfill the following:

* `libpll` is possible to compile
* the compiler gives no warnings when using the standard `libpll` Makefile (includes `-Wall`)
* your code follows the coding style
* you have tested the code and gives correct/meaningful results,
* you have run the test-scripts, and no errors/memory leaks were detected.

Once you pass the above requirements, you may push to the **dev** branch. Never push to the _master_ branch directly. The _master_ should contain a stable version at all times. Once, you commit and push to the _dev_ branch, one of the core `libpll` members will review your code, and merge it to the _master_ branch.

Also, try to minimize the number of your commits. Avoid unnecessary intermediate commits. We do not want to have the repository filled with meaningless commits.

## Programming Language

`libpll` is implemented fully in C with the use of Intel intrinsics for vector instructions, and occasionally parts in pure assembler.

If you are the smart-ass who discovered the computer and believes C++ and/or Java would have been better languages to use, then you should definitely **not** be contributing to `libpll` (or any other project).

## License

`libpll` is licensed under the [GNU Affero GPL](https://www.gnu.org/licenses/agpl-3.0.html). Make sure you agree with the terms of the license before pushing any code to the repository.