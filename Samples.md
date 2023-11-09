Here you can find some examples how to use Git.framework

## Table of contents
1. [Init a new repository and push to a remote](#init-a-new-repository-and-push-to-a-remote)
1. [Fetch & Pull](#fetch--pull)
1. [Clone](#clone)
1. [Working with remotes](#working-with-remotes)
1. [Listing references](#listing-references)
1. [Working with tags](#working-with-tags)
1. [Status of files](#getting-status-of-files)

### Init a new repository and push to a remote

> **Related commands**: 
> - git init --initial-branch=\<name\>
> - git remote add \<name\> \<url\>
> - git add \<file\>
> - git commit -m \<message\>
> - git push -u \<remote\> \<branch\>

```swift
let path: String // Path of a local repository
let remoteUrl: URL // Url of a remote repository

let initOptions = GitInitOptions()
initOptions.initialBranchName = "main"

// #1: git init --initial-branch=main
let repository = try GitRepository.create(atPath: path, options: initOptions)

// #2: git remote add origin <url>
let originRemote = try repository.addRemote(name: "origin", url: remoteUrl)

// #3: git add README.md
// Note: Assuming the file is already created on disk
try repository.add(files: ["README.md"])

let commitOptions = GitCommitOptions(message: "Initial commit")

// #4: git commit -m "Initial commit"
try repository.commit(options: commitOptions)

let pushOptions = GitPushOptions()
pushOptions.upstream = true
pushOptions.branches = .single(name: "main", remote: originRemote)

// #5: git push -u origin main
try repository.push(options: pushOptions)
```

### Fetch & Pull

> **Related commands**: 
> - git fetch
> - git pull

#### Default options

```swift
// git fetch --all --tags
try repository.fetchRemotes()

// git pull --no-commit
try repository.pull()
```

#### Custom options

```swift
let fetchOptions = GitFetchOptions()
fetchOptions.force = true
fetchOptions.tags = .none

// git fetch --force --no-tags
try repository.fetchRemotes(options: fetchOptions)

// git pull --commit
let pullOptions = GitPullOptions()
pullOptions.autoCommit = true

try repository.pull(options: pullOptions)
```

### Clone

> **Related commands**: 
> - git clone \<destination_url\> \<options\>

#### Default options

```swift
// git clone <url> --no-single-branch --quiet --progress
try repository.clone(atPath: localPath)
```

#### Custom options

```swift
let cloneOptions = GitCloneOptions()
cloneOptions.depth = .head
cloneOptions.quiet = true
cloneOptions.progress = false
cloneOptions.branches = .single(named: "main")
cloneOptions.tags = .noTags

// git clone <url> --depth 1 --quiet --single-branch --branch main --no-tags
try repository.clone(atPath: localPath, options: cloneOptions)
```

#### Shallow clone + Partial clone + Sparse checkout

```swift
let cloneOptions = GitCloneOptions()

// Limit the history of the clone to a single commit
cloneOptions.depth = .head

// Limit the list of branches to a single branch
cloneOptions.branches = .single(named: "main")

// Do not perform a checkout
cloneOptions.checkout = .noCheckout

// Indicate that the sparse checkout will be made
cloneOptions.sparse = .sparse

// Omit BLOB data during the clone
cloneOptions.filter = .omitAllBlobs

// git clone <url> --depth=1 --no-checkout --sparse --filter=blob:none --single-branch --branch main
try repository.clone(atPath: localPath, options: cloneOptions)

// git sparse-checkout add app/config
try repo.sparseCheckoutAdd(files: ["app/config"])

let reference = try repo.listReferences().references.first!
try repo.checkout(reference: reference)
```

### Working with remotes

> **Related commands**: 
> - git remote
> - git remote get-url --all \<name\>
> - git remote set-url \<name\> \<newurl\>
> - git remote rename \<old\> \<new\>

```swift
// #1. git remote
// #2. git remote get-url --all <name>
let remoteList = try repository.listRemotes()

// List all remotes in repository
for remote in remoteList {
    print(remote.name)
    print(remote.url)
}

// Take an action with origin
if var origin = remoteList.origin {
    // #3. git remote rename <old> <new>
    try origin.rename(to: "newName")
    
    // #4. git remote set-url <name> <newurl>
    try origin.changeURL(to: URL(string: "https://newRemoteUrl")!)
}
```

### Listing references

> **Related commands**: 
> - git for-each-ref

```swift
// Assuming path contains a valid git repository
let repository = try GitRepository(atPath: path)

// #1. git for-each-ref
let referencesList = try repository.listReferences()

// Iterate throw all references
for reference in referencesList {
    // refs/remotes/origin/feature/feature1
    print(reference.path)

    // remotes/origin/feature/feature1
    print(reference.name.fullName)

    // origin/feature/feature1
    print(reference.name.shortName)

    // feature/feature1
    print(reference.name.localName)

    // feature1
    print(reference.name.lastName)
}

// Get local branches only
let localBranches = referencesList.localBranches

// Get remote branches only
let remoteBranches = referencesList.remoteBranches

// Get all tags
let tags = referencesList.tags

// Get active branch
let activeReference = referencesList.currentReference
```

### Working with tags

> **Related commands**: 
> - git tag -a -m \<commit\>
> - git tag -d \<tagname\>
> - git tag -l \<pattern\>

```swift
// Assuming path contains a valid git repository
let repository = try GitRepository(atPath: path)

// #1. git tag -a -m
try repository.tag(options: .annotate(tag: "tag name", message: "Created tag 'tag name'")

// #2. git tag -a -m <commit>
try repository.tag(options: .annotate(tag: "tag name", message: "Created tag 'tag name'", commitHash: "e1f953fd")

// #3. git tag -d <tagname>
try repository.tag(options: .delete("tag name"))

// #4. git tag -l
try repository.listTags()

// #4. git tag -l <pattern>
try repository.listTags(options: .pattern("v-*"))
```

### Getting status of files

> **Related commands**: 
> - git status

```swift
// git status
let statusList = try repository.listStatus()

// Go throw each file that has modifications
for file in statusList {
    // Get a relative path to a file in a repository
    print("file: \(file.path)")

    // Get a file state in index
    switch file.state.index {
        // handle required statuses
    }
    
    // When just need to check for changes in index
    if file.hasChangesInIndex {
        // ...
    }
    
    // Get a file state in worktree:
    switch file.state.worktree {
        // handle required statuses
    }
    
    // When just need to check for changes in worktree
    if file.hasChangesInWorktree {
        // ...
    }
    
    // Check for conflicts
    switch file.state.conflict {
        // handle required statuses
    }
    
    // When just need to check for conflicts without knowing a concrete state
    if file.hasConflicts {
        // ...
    }
}
```