# phone

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/phone.svg)](https://bloodpkg.org/pkg/sv1ffff/phone/)

Reads a phone number the way people write it and gives back one form to store.

```
+20100651813
0100 651 813
+966551234567
```

The same Egyptian mobile, written `0100 651 813`, `(0100) 651-813`,
`+20 100 651 813` or `0020100651813`, all come out as `+20100651813`.

## Install

```sh
blood pkg add phone
```

## Use it

This program prints the three lines above. It runs as written, in a package
whose `entry` is `phone.main`.

```blood
namespace phone

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let out = std.io.StdoutWriter.new()
    let home = parse("0100 651 813", "EG") ?? Phone { country: "", national: "" }
    out.write_str("${e164(home)}\n")?
    out.write_str("${format_national(home)}\n")?
    let gulf = parse("+966 55 123 4567", "") ?? Phone { country: "", national: "" }
    out.write_str("${e164(gulf)}\n")?
    out.flush()?
    0
}
```

That prints:

```
+20100651813
0100 651 813
+966551234567
```

## What it does

```blood
let p = parse(text, "EG")   // the region is only needed when there is no + or 00
e164(p)                     // "+20100651813", the form you store
national(p)                 // "0100651813", the form a local dials
format_national(p)          // "0100 651 813", the form a person reads
is_mobile(p)                // true for an Egyptian number starting with 1
```

Spaces, dashes, dots, brackets and slashes are ignored. A leading `+` or `00`
means the number carries its own country code. A national number loses its
leading zero before the country code goes on, which is why `0100 651 813` and
`+20 100 651 813` land on the same value.

## When it refuses

Every refusal is a `Malformed` with a reason a person can read:

```
not a phone number: a 20 number has 9 to 10 digits after the country code, this one has 5 (in "12345")
not a phone number: the region "ZZ" is not one this package knows (in "12345")
not a phone number: there are no digits in it (in "not a number")
```

## The country table

Egypt, Saudi Arabia, the UAE, Kuwait, Qatar, Bahrain, Oman, Jordan, Lebanon,
Iraq, Palestine, Yemen, Sudan, Libya, Tunisia, Algeria, Morocco, Turkey, the
United States, Canada, the United Kingdom, Germany, France, the Netherlands,
Spain and Italy.

Each has a calling code and an accepted range for the part after it, so a
number of the wrong length is refused instead of stored.

## Tests

```sh
blood test
```

Eleven tests, offline. They cover the Egyptian mobile in four written forms,
brackets and separators, a US number with brackets, a UK mobile, a Gulf number
with its own country code, region in either case, and every refusal with its
exact message.

## Limits

- Twenty six countries, not the world. An unknown region is refused by name
  rather than guessed at.
- A number with no `+` and no `00` needs a region. `20100651813` on its own is
  ambiguous: it is a valid Egyptian number written without the plus, and it
  could also be a national number somewhere else. Guessing is how numbers get
  attached to the wrong person.
- No carrier lookup, no line type beyond a mobile check, no formatting per
  operator.
- No vanity numbers or letters: `1-800-FLOWERS` has no digits and is refused.

## License

MIT. See LICENSE.
