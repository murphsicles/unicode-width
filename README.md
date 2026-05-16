# Unicode Width — Display Width of Unicode Characters for Zeta

A Zeta port of the Rust `unicode-width` crate. Determines the displayed width of `char` and `str` types according to Unicode Standard Annex #11.

## Features

- `UnicodeWidthChar` trait with `width()` and `width_cjk()` methods
- `UnicodeWidthStr` trait with `width()` and `width_cjk()` methods
- Proper handling of CJK, emoji, zero-width characters, and ligatures
- `UNICODE_VERSION` constant

## Usage

```zeta
use @text/unicode_width.{UnicodeWidthStr, UnicodeWidthChar};

assert_eq('A'.width(), 1);
assert_eq('文'.width(), 2);
assert_eq('文'.width_cjk(), 2);
assert_eq("Hello".width(), 5);
assert_eq("Ｈｅｌｌｏ".width(), 10);
```

## Release Notes

### v0.2.0 — Unicode Width for Zeta

- Initial Zeta port of `unicode-width` v0.2.0
- `UnicodeWidthChar` and `UnicodeWidthStr` traits
- CJK width calculation via `width_cjk()`
- Unicode 16.0 width tables
- MIT License
