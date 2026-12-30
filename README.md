# dice_core

[![Crates.io](https://img.shields.io/crates/v/dice_core.svg)](https://crates.io/crates/dice_core)
[![Documentation](https://docs.rs/dice_core/badge.svg)](https://docs.rs/dice_core)

Parse and roll dice notation like `2d6+3` in Rust. You get the total, every individual roll, and the modifier.

## Installation

```sh
cargo add dice_core
```

Requires Rust 1.85 or later.

## Usage

```rust
use dice_core::{DiceError, roll};

fn main() -> Result<(), DiceError> {
    let result = roll("1d20+1d4+3")?;

    println!("{result}");
    println!("Total: {}", result.total);
    println!("Rolls: {:?}", result.dice_rolls);

    Ok(())
}
```

```text
[14, 3] + 3 = 20
Total: 20
Rolls: [14, 3]
```

Subtracted dice appear as negative rolls, so `2d6-1d4` might print `[5, 3, -2] = 6`.

### Reproducible rolls

Pass a 32-byte seed to get the same rolls every time, for tests or replays:

```rust
use dice_core::{DiceError, roll_with_seed};

fn main() -> Result<(), DiceError> {
    let first = roll_with_seed("4d6", [42; 32])?;
    let second = roll_with_seed("4d6", [42; 32])?;

    assert_eq!(first.dice_rolls, second.dice_rolls);

    Ok(())
}
```

## Notation

An expression is one dice term, followed by any number of dice terms or whole numbers to add or subtract. Whitespace is ignored, and `d` can be upper or lower case.

| Expression  | Meaning                                    |
| :---------- | :----------------------------------------- |
| `d20`       | Roll one 20-sided die                      |
| `2d6`       | Roll two 6-sided dice                      |
| `2d6 + 5`   | Roll two 6-sided dice and add 5            |
| `3d8-2`     | Roll three 8-sided dice and subtract 2     |
| `1d20+1d4`  | Roll a d20 and a d4 and add them           |
| `2d6-1d4+3` | Roll 2d6, subtract a d4 and add 3          |

### Limits

| Value                       | Minimum    | Maximum        |
| :-------------------------- | :--------- | :------------- |
| Dice                        | 1 per term | 1,000 in total |
| Sides per die               | 1          | 100            |
| Combined modifier           | -1,000,000 | 1,000,000      |

## Errors

Invalid input returns a `DiceError` that names the part at fault:

| Expression    | Error                              |
| :------------ | :--------------------------------- |
| `1.5d6`       | `FloatParseError(Quantity, 1.5)`   |
| `1d6.2`       | `FloatParseError(Sides, 6.2)`      |
| `1d6+1.5`     | `FloatParseError(Modifier, 1.5)`   |
| `0d6`         | `BelowMinimum(Quantity, 0)`        |
| `1d0`         | `BelowMinimum(Sides, 0)`           |
| `1001d6`      | `LimitExceeded(Quantity, 1001)`    |
| `1d101`       | `LimitExceeded(Sides, 101)`        |
| `1d6+1000001` | `LimitExceeded(Modifier, 1000001)` |
| `2d6 hello`   | `InvalidFormat(..)`                |

See the [API documentation](https://docs.rs/dice_core) for every type and variant.

## Not supported yet

- Expressions that start with a number, such as `5+2d6`
- Multiplication, division and parentheses, such as `(1d20+5)/2`
- Keeping or dropping dice, such as `4d6kh3`
- Exploding dice, such as `1d6!`
- Fate dice, such as `4dF`

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT), at your option.
