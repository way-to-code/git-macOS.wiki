## Table of contents
1. [Git.framework](#git.framework)
2. [Appstore notes](#appstore-notes)
3. [Documentation](#documentation)
   1. [Basics](https://github.com/way-to-code/git-macOS/wiki/Basics)
   1. [Clone](https://github.com/way-to-code/git-macOS/wiki/Cloning)
   1. [Samples](https://github.com/way-to-code/git-macOS/wiki/Samples)

## Git.framework
`Git.framework` is a high level wrapper for `git` executable for macOS written in Swift. It works with installed `git` and executes git commands by spawning new processes and using well made `git` command design. 

If `git` executable is not installed in the system, `Git.framework` won't work for you.

The goal of this project is to create a simple wrapper for command line utils that should help in calling `git` from `Swift`.

## Appstore notes
Initially `Git.framework` was created to be used in local environment with no intention to go Appstore. Most probably, Apple review won't be passed as XPC Service is required for this purpose. You may read more about [XPC here](https://developer.apple.com/documentation/xpc). 

If Appstore is your choice, you can try another options like [`Swift` bindings](https://github.com/SwiftGit2/SwiftGit2) to [`libgit2`](https://libgit2.org).

## Documentation
- [Basics](https://github.com/way-to-code/git-macOS/wiki/Basics)
- [Clone](https://github.com/way-to-code/git-macOS/wiki/Cloning)
- [Samples](https://github.com/way-to-code/git-macOS/wiki/Samples)