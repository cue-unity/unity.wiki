Frequently asked questions about the `unity` project.

#### What is the overlap between `unity` testscripts and `cue cmd`?

#### Why are `unity` tests run in a copy of the CUE module?

#### What commands are available within a `unity` `testscript` test script?

* `cue` will run the version of `cmd/cue` under test
* the standard [`testscript`](https://pkg.go.dev/github.com/rogpeppe/go-internal@v1.7.1-0.20210301144926-2630b2f15b04/testscript) commands like `cd`, `chmod`, ...