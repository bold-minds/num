# num

[![tests](https://github.com/bold-minds/num/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/num/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/440c2023b36130e54988b83d353bb06b/raw/coverage.json)](https://github.com/bold-minds/num/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/num.svg)](https://pkg.go.dev/github.com/bold-minds/num)
[![License: MIT](https://img.shields.io/github/license/bold-minds/num)](LICENSE)

Numeric ranges as slices, with `StartAt`, `StepBy` and `Inclusive` options, for integer and floating-point types.

## Why

Go 1.22's `for i := range N` covers `0..N-1` in steps of 1. `num` covers the
rest with one function: other starts, other steps, inclusive ends, reverse
ranges and floats, returned as a `[]T` you can sort, slice or pass on. It
has no dependencies, and its guards bound memory and run time even for
NaN, infinite or too-small float inputs.

## Install

```bash
go get github.com/bold-minds/num
```

Requires Go 1.21 or later (see `go.mod`).

## Quick start

```go
package main

import (
    "fmt"

    "github.com/bold-minds/num"
)

func main() {
    // Basic: 0..4
    fmt.Println(num.NewNumberRange(5))
    // → [0 1 2 3 4]

    // Start + step: 2, 5, 8
    fmt.Println(num.NewNumberRange(10, num.StartAt(2), num.StepBy(3)))
    // → [2 5 8]

    // Inclusive end: 0..5
    fmt.Println(num.NewNumberRange(5, num.Inclusive[int]()))
    // → [0 1 2 3 4 5]

    // Negative range: -5..-1
    fmt.Println(num.NewNumberRange(0, num.StartAt(-5)))
    // → [-5 -4 -3 -2 -1]

    // Float step: 0, 0.25, 0.5, 0.75
    fmt.Println(num.NewNumberRange(1.0, num.StartAt(0.0), num.StepBy(0.25)))
    // → [0 0.25 0.5 0.75]
}
```

Output:

```text
[0 1 2 3 4]
[2 5 8]
[0 1 2 3 4 5]
[-5 -4 -3 -2 -1]
[0 0.25 0.5 0.75]
```

More: `NewNumberRange(0, StartAt(5))` is `[5 4 3 2 1]` (a start above the
end counts down), and `NewNumberRange(10, StepBy(2))` is `[0 2 4 6 8]`.

## API

### `func NewNumberRange[T Numeric](end T, opts ...RangeOption[T]) []T`

Returns the values from `start` (default `0`) towards `end` in steps of
`step` (default `1`), excluding `end` unless `Inclusive` is passed. A start
above the end gives a descending range. When `start == end` the result is
empty, even with `Inclusive`. The result is never nil.

### Options

`type RangeOption[T Numeric] func(*rangeConfig[T])` — options can only be
made with the three functions below. If an option is passed more than once,
the last one wins.

| Option | Effect |
|---|---|
| `func StartAt[T Numeric](start T) RangeOption[T]` | Start at `start` instead of `0`. |
| `func StepBy[T Numeric](step T) RangeOption[T]` | Step by `step` instead of `1`. `0` is replaced with `1`. Negative steps use `abs(step)`; direction comes from start vs end. |
| `func Inclusive[T Numeric]() RangeOption[T]` | Include `end` when the steps land on it. |

### `type Numeric`

```go
type Numeric interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
        ~float32 | ~float64
}
```

The same set as `golang.org/x/exp/constraints.Integer | constraints.Float`,
declared locally so `num` has no dependencies. The `~` means defined types
such as `type Port uint16` work too.

### `const MaxElements = 10_000_000`

The most elements one call returns. A longer range is cut off at
`MaxElements`; to tell that apart from a range that really ended there,
check your bounds against `MaxElements` before calling.

## When to use it instead of `for i := range N`

Prefer the language form when it fits:

```go
for i := range 10 { /* ... */ }
```

Use `num.NewNumberRange` when you need a start other than 0, a step other
than 1, an inclusive end, a descending range, floats, or a slice rather
than a loop.

## Safety guarantees

`NewNumberRange` can be called with untrusted numeric input:

- **At most `MaxElements` elements** per call. Beyond that the result is
  truncated instead of looping until float precision runs out.
- **NaN step** returns an empty slice; so does a NaN start or end.
- **Inf step** returns just `[start]`.
- **Zero step** is replaced with 1, so `StepBy(0)` cannot loop forever.
- **Precision exhaustion** stops at the first step that does not move:
  `NewNumberRange(1e20+1e6, StartAt(1e20), StepBy(1.0))` returns `[1e+20]`,
  because `1e20 + 1` is `1e20` in float64.
- **Integer extremes**: inclusive ranges that end at the type's minimum or
  maximum, such as `uint8(255)` or `int8(-128)`, stop there without
  wrapping around, and a step that would carry past the type's limit ends
  the range instead of wrapping: `NewNumberRange[int8](127, StepBy[int8](100))`
  is `[0 100]`.

## Non-goals and limitations

- **No iterator form.** The result is always a slice; for lazy iteration
  use `for i := range N` or a loop of your own.
- **No errors.** Nothing to report on well-typed input, so there are no
  `Must*` variants. NaN bounds give an empty slice rather than an error;
  validate them first if you need to know.
- **The most negative step cannot be flipped.** `StepBy[int8](-128)` (the
  minimum of any signed type) has no positive counterpart in that type, so
  the result is just `[start]`.
- **No unbounded ranges.** `MaxElements` is a hard limit. A billion-element
  sequence is better written as a loop than held in memory.

## Related bold-minds packages

- [`bold-minds/each`](https://github.com/bold-minds/each): slice operations
  such as filter and group. `num` makes slices; `each` works on them.
- [`bold-minds/list`](https://github.com/bold-minds/list): set operations on
  slices (union, intersect, difference).
- [`bold-minds/to`](https://github.com/bold-minds/to): safe type conversion,
  for turning user input into the numbers you pass to `NewNumberRange`.

## License

MIT. See [LICENSE](LICENSE).
