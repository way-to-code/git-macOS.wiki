1. [Simple clone](#simple-clone)
2. [Clone options](#clone-options)
3. [Tracking progress](#tracking-progress)
4. [Shallow clone](#shallow-clone)
5. [Cloning at temporary paths](#cloning-at-temporary-paths)
6. [Repository path](#repository-path)

## Simple clone

```Swift
let repository = GitRepository(from: url)
try repository.clone(at: localPath)
```

## Clone options
You may specify a set of options for the clone operation represented by `GitCloneOptions` object.

```Swift
let options = GitCloneOptions()

// Set --no-checkout option for the clone operation
options.checkout = .noCheckout

try repository.clone(at: localPath, options: options)
```

**Tip:** You may read about more available options in `GitCloneOption` description.

## Shallow clone
To limit `git` repository downloading by a single commit you may specify `depth` option:

```Swift
let options = GitCloneOptions()

// Set `git` clone --depth 1
options.depth = .head

try repository.clone(at: localPath, options: options)
```

This may be useful when you want to clone a repo, make changes to some files and push the changes back. Depth option will limit commit history downloading by just a single commit which will reduce the downloading size.

## Tracking progress

```Swift
let tracker = MyCustomObject()

do {
    let repository = try GitRepository(from: url)
    repository.delegate = tracker

    try repository.clone(at: localPath)
} catch {
    // handle error
}

// Implement RepositoryDelegate protocol in order to track the events
extension MyCustomObject: RepositoryDelegate {
func repository(_ repository: Repository, didProgressClone progress: String) {
}
```

## Cloning at temporary paths
Sometimes in can be useful to clone a repo at some path, make quick changes and push it back. For this purpose you may use `cloneAtTemporaryPath` method on `GitRepository`

```Swift
func clone() {
   let repository = GitRepository(from: url)
   try repository.cloneAtTemporaryPath()
}
```

Thus, a new temporary path will be created in the system and the clone operation will be performed there. Temporary path will exist until the repository instance is alive. In the example above, temporary path will be freed as soon as `clone` method scope is finished.

## Repository path
To get a local path of a repository you can use `localPath` variable on `GitRepository` instance

```Swift
try repository.cloneAtTemporaryPath()

// Prints a local temporary path of a repository instance
print(repository.localPath)
```