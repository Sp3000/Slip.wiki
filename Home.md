# Introduction

Slip is based on regexes, and is designed to be readable and easy to pick up for people who are familiar with regexes. Feel free to submit a ticket if you find any bugs :)

[Online interpreter here](https://slip-online.herokuapp.com/).

# News

## Next update

* `r` no-repeat flag will be renamed to `e` for exclusive to make way for `r`ectangular padding mode.
* Fix capturing behaviour of recursive regexes and non-capturing groups
* Fix `?` behaviour for`^+` and `^*` to use BFS

## 5 Apr

* <b>Now with an [online interpreter](https://slip-online.herokuapp.com/)!
* Efficiency update, complete internal reimplementation, so there may be bugs
* `,:;` and `(?,) (?:) (?;)` no match/no disp single char and groups
* Major syntax changes and flag changes
* `$^` anchor
* `^T` for `(<|>)`
* Recursive regexes (partially working)

## 31 Mar

* Predefined character classes. See below for details.
* Lazy quantifiers
* Custom anchors, where `$<lowercase>` sets and anchor and `$<uppercase>` matches it.

## 30 Mar
* Output mode flags `FNPV`
* Implementation for matching no longer recursive, but still quite inefficient
* Test build has char ranges and `[pos|neg]` char classes

# Running instructions

    py -3 regex.txt input.txt <flags>

Replace `py -3` with `python` or similar, depending on your installation.

## Flags

Flags can be one of:
* `i`: Case insensitive mode
* `r`: No repeat mode - cannot move over the same square twice
* `v`: verbose mode

* `f`: First match only
* `o`: Overlapping matches
* Output modes
    * `n`: Number of matches
    * `p`: Position of matches

Flags can be uppercase or lowercase.

# Predefined character classes

Slip has the following predefined character classes:

* `` `a ``: Alphabetical (uppercase/lowercase letter)
* `` `c ``: Consonant (upper/lowercase)
* `` `d ``: Digit (0-9)
* `` `h ``: Hexdigit (0-9a-fA-F)
* `` `l ``: Lowercase letter
* `` `o ``: Octdigit (0-7)
* `` `p ``: Punctuation
* `` `s ``: Whitespace (but not newlines)
* `` `u ``: Uppercase letter
* `` `v ``: Vowel (upper/lowercase)
* `` `w ``: Word character (a-zA-Z0-9_)
* `` `y ``: Vowel with y (upper/lowercase)

Note that `b` for word boundary is not yet implemented. Using the corresponding uppercase character matches the negation, e.g. `` `D `` for any char that's not a digit.

# Features (implemented)

## Normal regex features
  * Concatenation `abc`
  * Alternation `a|b|c`
  * Groups `(abc)`
  * Non-capturing groups `(?:abc)`
  * `*+?` and `{n} {,n} {n,} {m,n}` quantifiers, as well as their lazy counterparts.
  * Case insensitivity flag
  * Character classes and negated character classes (mostly implemented - some chars still need escaping inside)
  * Predefined character classes

## Other features

### Movement

  * `<`, `>`: Turn left/turn right 90 degrees
      * `^T` is a shortcut for `(<|>)`
  * `^0`, `^1`, `^2`, ... ,`^7`: Set the match pointer's direction to N, NE, E, SE ... (going clockwise) respectively.
      * `^*` is a shortcut for `(^0|^1|^2|^3|^4|^5|^6|^7)`
      * `^+` is a shortcut for `(^0|^2|^4|^6)`
  * `/`, `\`: Slip left/right orthogonal to the current direction
  * `#`: No-move, prevent moving after matching next char
  * `%`: No-slip, prevent next slip command from activating

### Anchors
  * `$0`, `$1`, `$2`, ..., `$7`: Anchors for N edge, NE corner, E edge, SE corner etc.
      * `$*` anchors any corner (*not* edges or corners, which makes no sense)
      * `$+` anchors any edge
  * `$<lowercase>`: Set a custom anchor
  * `$<uppercase>`: Match a custom anchor of the corresponding lowercase
  * `$^`: Match if the next movement would put the match pointer out of bounds (ignoring the no-move flag)
  
### Extended regex features
  * `(?_(<group_num>) <regex> )`: Length assert. Only match `<regex>` if it's the same length as group `<group_num>`
  * `(?| <regex> )`: Stationary group. Match regex, but reset position after the match (like a lookahead, but matching)
  * `[pos|neg]`: Character classes which are equivalent to `(?![neg])[pos]`, i.e. matches chars in the first compartment not in the second. For example, `[a-z|aeiou]` matches all lowercase consonants.
  * `,:;` Related `.`-like commands
      * `,`: Match single char but don't display in result
      * `:`: Display single char but don't match
      * `;`: Don't match, don't display (i.e. move pointer forward)
  * `(?, <regex>)`, `(?: <regex>)`, `(?; <regex>)`: Group versions of the above commands. Note that `(?:)` is just a standard non-capturing group. Only `(?,)` increases group numbering.

# Features (planned/idea list)
  * Fix literals/character classes (partially complete)
  * Lookaheads/negated lookaheads (but not lookbehinds)
  * Even more efficient code!
  * `(?(<group num>) <yes regex> | <no regex> )`
  * Balancing groups!
  * Flag to toggle traversal into empty territory for non-rectangular
  * Custom directions?
  * Flood fill?
  * `(?<num>)` and `(?R)` for pattern reuse
  * `m` flag for maximal matches only, i.e. those which aren't subsets of other matches
  * More directional options, each `^T` for turn left/right, `^V` for `(^0|^4)`
  * `g` flag to output groups for debugging
  * Addition and subtraction of lengths for length assert
  * Position set/position reset like Golfish
  * `^!` for inverted mode to reflect `<>/\`
  * `a` flag for match all if match found
  * More relative direction operators - `<>` but rotate 45 degrees, reflect direction, get current direction?
  * `v` flag which allows taking input which can be insert the code before it is run (!), e.g. `a{&0}` puts the first input integer inside, e.g. `5 -> a{5}` and that is run.
  * Template matching
  * Output templates
  * Specifically designate matched cells as no-repeat, possibly with an associated direction
  * Change default to `n`? Specify separator for other mode? (default `\n\n`)