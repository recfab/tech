---
created: 2022-12-09T23:47:21-08:00
title: Integer types and their limits
---
## Unsigned integers

The minimum value for all unsigned integers is by definition `0`, so only max value is listed here.

| bits |           max |                max (exact) |
| ---- | ------------: | -------------------------: |
| 8    |     $2^8 - 1$ |                        255 |
| 16   |  $2^{16} - 1$ |                     65,535 |
| 32   |  $2^{32} - 1$ |              4,294,967,295 |
| 64   |  $2^{64} - 1$ | 18,446,744,073,709,551,615 |
| 128  | $2^{128} - 1$ |                            |

## Signed integers

| bits |        min |                min (exact) |           max |               max (exact) |
| ---: | ---------: | -------------------------: | ------------: | ------------------------: |
|    8 |     $-2^7$ |                       -128 |     $2^7 - 1$ |                       127 |
|   16 |  $-2^{15}$ |                    -32,768 |  $2^{15} - 1$ |                    32,767 |
|   32 |  $-2^{31}$ |             -2,147,483,648 |  $2^{31} - 1$ |             2,147,483,647 |
|   64 |  $-2^{63}$ | -9,223,372,036,854,775,808 |  $2^{63} - 1$ | 9,223,372,036,854,775,807 |
|  128 | $-2^{127}$ |                            | $2^{127} - 1$ |                           |
## References

- [Integral numeric types \| Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)
- [Numeric types - The Rust Reference](https://doc.rust-lang.org/reference/types/numeric.html)