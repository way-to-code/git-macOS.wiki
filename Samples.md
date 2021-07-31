Here you can find some examples how to use Git.framework

## Table of contents
1. [Init a new repository and push to a remote](#init-a-new-repository-and-push-to-a-remote)
1. [Working with remotes](#working-with-remotes)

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
let repository = try GitRepository.createRepository(atPath: path, options: initOptions)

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
    for remote in remoteList.remotes {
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