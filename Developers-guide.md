This page explains the basic workflow used in the development of statismo.

## A step by step guide to the git/github workflow

### Fork the repository
Create your own fork of the repository and clone it on your system.
You will find detailed instructions on how to do this in this [article](https://help.github.com/articles/fork-a-repo) .

### Create a new branch
 Create a new branch (from the master branch) for the feature you want to develop 

~~~
$git checkout master
$git checkout -b my-feature-branch`
~~~

### Implement your feature
Do the development. Commit using the usual git commands
`$git add ... ` `$git commit ...`, etc. (If you are new to git, you can read up the basics 
in this [book](http://git-scm.com/book)).

### Synchronize upstream changes
Once the development is complete, you need to synchronize your local repository with the 
upstream (which may have new changes in the meantime).  
To do this, checkout the master branch and pull the changes from the upstream repository.

~~~
$git checkout master
$git fetch upstream
$git pull --rebase upstream master
~~~

Then go back to your feature branch, `$git checkout my-feature-branch`
and rebase the changes into your feature branch 

~~~
$git rebase master
~~~

### push changes to github and create pull requst
Now you can push your changes to github `$git push origin my-feature-branch` and 
create a pull request (see this [article](https://help.github.com/articles/creating-a-pull-request))



## Do's and don'ts 
* Always create a new branch from the master branch for every feature you develop. 
    * Never work directly in the master branch *
* Always test that your contribution compiles
    * You may have to run a `$make clean` to enforce that all parts are rebuilt
* Write descriptive commit messages that clearly explain the task that you worked on. 
  Start by providing a one line description of your commit (< 80 characters)
  Then detail the content of your commit in a separate paragraph
* In case the Python Wrappings work on your system, run the unit tests.

## How to run the unit tests
There are two types of unit tests. One test suite tests the Representers. These tests are written in C++ and can be compiled by switching on the feature BUILD_REPRESENTER_TESTS in CMake (you only see the feature in advanced mode). To run the tests, simply type make test in the build directory. 

The second, and more important, test suite is written in Python. In order to be able to run these tests, the  Python Wrapping of statismo has to be enabled in the CMake (BUILD_PYTHON_WRAPPING_VTK). To run these tests, type `$make unit_test`.
