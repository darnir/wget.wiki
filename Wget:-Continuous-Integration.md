Wget needs more and frquest tests on multiple platforms and over various option permutations. We already have a test suite that covers a significant percentage of possible issues, but not all of them.

## Continuous Integration


|Platform  | Continuous Integration  | Status |
|----------|-------------------------|---|
| Linux    | Travis-CI               | Almost ready to set up |
| OSX      | Travis-CI               | Not Started |
| Windows  | Appveyor                | Not Started |
| BSD      | N/a                     | Need to look for one. FreeBSD? |
| Solaris  | Dagobert's Build Farm   | Deployed |
| VMS      | N/a                     | No Idea |

A basic Travis-CI Set up is available in the Travis Branch on this repository. I will work a little more on it and then merge the .travis.yml into Master for proper testing.
It should not be too hard to extend this for OSX

I recently spoke to a few developers from FreeBSD, and they stated that FreeBSD has a couple of Build Farms that run 24x7 to ensure that various software is ported correctly to and compiles well on BSD machines. We could ask them for a slot for Wget to ensure proper running of Wget on those machines too.

## Static Analysis

We currently have LLVM's Static Analyzer running on Wget's code base daily on Daniel's server. The mailing list requires more visibility about that. 

Also, it should not be too hard to automatically fire a check using Coverity. I have done some work along those lines, needs a little more.