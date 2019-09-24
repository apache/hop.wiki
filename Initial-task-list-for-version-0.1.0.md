# Hop Task List

## Introduction

A lot of refactoring is going to take place in Hop to rectify old code structures.
This document aims to guide folks to tasks they might want to pick up.

## Tasks

### Remove library dependencies to Pentaho

The goal is to remove the Pentaho maven server dependency and possibly have other plugins later on with the same functionality. It will make the code cleaner and easier to manage.
See [issue #1](https://github.com/project-hop/hop/issues/1) 

### Database Dialog

Remove it and write a SWT dialog variant without XUL dependencies
See [issue #2](https://github.com/project-hop/hop/issues/2)

### Repository

Remove all repository references in the code
See [issue #3](https://github.com/project-hop/hop/issues/3)

### Karaf

Let's remove the Karaf dependencies from the codebase to allow us to speed up startup performance and more easily create and use things like fat jars.
See [issue #4](https://github.com/project-hop/hop/issues/4)

### Rename packages

Re-factor all org.pentaho.di packages to org.hop
See [issue #5](https://github.com/project-hop/hop/issues/5)



