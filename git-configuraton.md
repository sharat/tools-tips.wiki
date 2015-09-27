
# How do I install brew?
Fire up Terminal app and paste the following to install [brew](http://brew.sh/)
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# How do I install latest version of Git?
OS X Comes with git by default as part of command-line tools. If you’re up to date withe the code, you’re pretty close to recent version of git.

However, the best way to keep up to date is to install git via [brew](http://brew.sh/).

```
brew install git
```

Make sure that you run this once in a while to stay with the most recent version of the softwares installed with brew.

```
brew update && brew upgrade && brew cleanup
```

# Tell me what’s git?
Git is a version control based on Directed Acyclic Graph. The file system is an out of the graph structure stored within the .git directory in the source file. Git can regenerate the files blitfast.

You can visualize git as a graph of commits and it’s connected in a graph fashion.

Branches are the core of git. You can create zillions of branch in a repository and switch to branches super fast! With one copy of source code, youc can work on different features independently and you can also view others work and merge them without hurting your work in progress.

# What are some of the common operations carried out with Git?
<WIP>