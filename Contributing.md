# Contributing

This page explains how to contribute to e4b (it completes [CONTRIBUTING.md](https://github.com/bazelbuild/e4b/blob/master/CONTRIBUTING.md)).

## Before you contribute
**Before we can use your code, you must sign the
[Google Individual Contributor License Agreement](https://developers.google.com/open-source/cla/individual?csw=1)
(CLA)**, which you can do online.

The CLA is necessary mainly because you own the copyright to your changes,
even after your contribution becomes part of our codebase, so we need your
permission to use and distribute your code. We also need to be sure of
various other things — for instance that you'll tell us if you know that
your code infringes on other people's patents. You don't have to sign
the CLA until after you've submitted your code for review and a member has
approved it, but you must do it before we can put your code into our codebase.

Before you start working on a larger contribution, you should get in touch
with us first. Use the issue tracker to explain your idea so we can help and
possibly guide you.

### The small print
Contributions made by corporations are covered by a different agreement than
the one above, the
[Software Grant and Corporate Contributor License Agreement](https://cla.developers.google.com/about/google-corporate).

## Code reviews

* **All submissions, including submissions by project members, require review.**
* You can send contribution through Github Pull requests. Ping [__damienmg__](https://github.com/damienmg) for review.
* Make sure all contributions are sufficiently tested and build with bazel (i.e. make sure `bazel test ...` passes all tests).

## How to develop e4b?

The eclipse build with Bazel but the `com.google.devtools.bazel.e4b` plugins is an Eclipse project and can be open with [Eclipse PDE](http://www.eclipse.org/pde/) directly. So opening the plugin in Eclipse step by step is:

- Git clone the e4b repository.
- Open [Eclipse PDE](http://www.eclipse.org/pde/) and go to File/Import...
- Select "Existing Projects into Workspace"
- In the new window select the directory where you cloned e4b, you should see a `com.google.devtools.bazel.e4b` project, select it and click "Finish"

## What to contribute?

If you want to get started you can see the list of low hanging fruits [here](https://github.com/bazelbuild/e4b/labels/Low%20hanging%20fruit). If you want, you can also contribute to [more serious projects](PendingProjects)