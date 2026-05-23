# novus-core

Core utility library for Novus programs.

## Features

- Math utilities (min, max, abs)
- String helpers

## Usage

```novus
import core core;

let smaller: i32 = core.min(10, 20);
let larger: i32 = core.max(10, 20);
let absolute: i32 = core.abs(-5);
```

## Functions

- `min(a, b) -> i32` — Returns minimum of two values
- `max(a, b) -> i32` — Returns maximum of two values
- `abs(val) -> i32` — Returns absolute value
- `string_len(s) -> i32` — Returns length of string
