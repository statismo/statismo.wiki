This page explains how you can contribute to statismo. 



## A step by step guide
1. Create your own fork of the repository and clone it on your system.
You will find detailed instructuions on how to do this in this [article](https://help.github.com/articles/fork-a-repo) .
2. Create a new branch (from the master branch) for the feature you want to develop 

~~~
$git checkout -b my-feature-description
~~~
3. Develop your feature. Commit the features using the usual git commands
`$git add ... ` `$git commit ...`, etc. If you are new to git, you can read up the basic 
in this [book](http://git-scm.com/book).




## Do's and don'ts 
* Always test that your contribution compiles
    * You may have to run a $ make clean to enforce that all parts are rebuilt
* Make sure that the unit tests pass
* Write descriptive commit messages that clearly explain the task that you worked on

## How to run the unit tests