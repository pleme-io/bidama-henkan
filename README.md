# bidama-henkan

henkan (変換): conversion — a compiler as many small passes, each a rewrite between two declared languages: a language is the set of form heads a tree may hold with their argument counts, a pass names the language it reads and the one it writes plus a table of rewrites by head, and checks its input and its output so a rewrite that leaves a form its target forbids is refused where it is made (`docs/PURE-BLUE.md` B0)

henkan (変換): a blue bidama: conversion — a compiler as many small passes, each a rewrite between two declared languages

## Use

In a project's Bluefile:

```
source("bidama-henkan", "github:pleme-io/bidama-henkan", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("henkan", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/henkan/henkan.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/henkan` with its history.
