# x [![CI](https://github.com/frantjc/x/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/frantjc/x/actions) [![godoc](https://pkg.go.dev/badge/github.com/frantjc/x.svg)](https://pkg.go.dev/github.com/frantjc/x) [![license](https://img.shields.io/github/license/frantjc/x)](LICENSE)

A collection of [Go](https://go.dev) packages amassed over the years which each feel like they should be a part of their corresponding standard library package.

## Install

```sh
go get github.com/frantjc/x
```

## Use

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"strings"

	xerrors "github.com/frantjc/x/errors"
	xos "github.com/frantjc/x/os"
	xslices "github.com/frantjc/x/slices"
	xstrings "github.com/frantjc/x/strings"
)

func main() {
	words := strings.Fields("the quick brown fox jumps over the lazy dog")

	// Array-like helpers, as in JavaScript.
	long := xslices.Filter(words, func(w string, _ int) bool {
		return len(w) > 3
	})
	fmt.Println(xslices.Join(long, ", "))
	// quick, brown, jumps, over, lazy

	lengths := xslices.Map(words, func(w string, _ int) int {
		return len(w)
	})
	fmt.Println(xslices.Reduce(lengths, func(sum, n, _ int) int {
		return sum + n
	}, 0))
	// 35

	fmt.Println(xslices.Unique([]string{"a", "a", "a", "b", "b", "c", "a"}))
	// [a b c]

	// Add a prefix or suffix only if it's missing.
	fmt.Println(xstrings.EnsurePrefix("example.com", "https://"))
	// https://example.com

	// Treat errors that you expect as success.
	err := xerrors.Ignore(os.Remove("does-not-exist"), fs.ErrNotExist)
	fmt.Println(err)
	// <nil>

	// Exit with 0 for nil, an ExitCodeError's code, or else 1.
	xos.ExitFromError(err)
}
```
