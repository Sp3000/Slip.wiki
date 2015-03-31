# Introduction

Slip is based on regexes, and is designed to be readable and easy to pick up for people who are familiar with regexes. Unfortunately it's very buggy right now though (new language, what can you do?)

# News

## 31 Mar

* Predefined character classes. See below for details.
* Non-greedy matching `*?` and `+?`.
* Custom anchors, where `$<lowercase>` sets and anchor and `$<uppercase>` matches it.

## 30 Mar
* Output mode flags `FNPV`
* Implementation for matching no longer recursive, but still quite inefficient
* Test build has char ranges and `[pos|neg]` char classes

## 12 Mar

* `%` for no slip
* `o` overlapping match mode

# Running instructions

    py -3 regex.txt input.txt <flags>

Replace `py -3` with `python` or similar, depending on your installation.

Flags can be one of:
* `i`: Case insensitive mode
* `n`: No repeat mode - cannot move over the same square twice
* `o`: Overlapping matches
* Output modes
    * `F`: Output first match only
    * `N`: Change output to only print the number of matches
    * `P`: Output the `x,y` coordinate from which each match starts
    * `V`: Verbose output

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

The following features are the same as normal regexes:
  * Concatenation `abc`
  * Alternation `a|b|c`
  * Groups `(abc)`
  * Non-capturing groups `(?:abc)` (partially - these still increment the group numbering)
  * `*+?` and `{n} {,n} {n,} {m,n}` quantifiers. Non-greedy for `*+` has been implemented, but not `{}`.
  * Case insensitivity flag
  * Character classes and negated character classes
  * Predefined character classes

The following are different from regexes:
  * Turn left/turn right 90 degrees `<>`
  * `^0 ^1 ^2 ... ^7`: set match pointer direction to N, NE, E, SE ... (going clockwise) respectively. `^8` is a shortcut for `(^0|^1|^2|^3|^4|^5|^6|^7)`, while `^9` is a shortcut for `(^0|^2|^4|^6)`.
  * `$0 $1 $2 ... $7`: anchors for N edge, NE corner, E edge, SE corner etc. `$8` anchors any edge and `$9` anchors any corner.
  * Custom anchors, where `$<lowercase>` sets an anchor and `$<uppercase>` matches it, e.g. `$a` is paired with `$A`.
  * Slip left/slip right `/\`, moving orthongally to the current direction
  * `#`: No-move: prevent moving after matching next char
  * `%`: No-slip: prevent next slip command from activating
  * Length assert `(?_(<group_num>) <regex> )`: only match `<regex>` if it's the same length as group `<group_num>`
  * Stationary group `(?| <regex> )`: match regex, but reset position after the match (like a lookahead, but matching)
  * `!` matches a single char but doesn't display
  * `[pos|neg]` character classes which are equivalent to `(?![neg])[pos]`, e.g. `[a-z|aeiou]` matches all lowercase consontants.

# Features (planned)
  * Fix literals/character classes (partially complete)
  * Lookaheads/negated lookaheads (but not lookbehinds)
  * More efficient code!
  * Make `(?_() ... )` not auto-group somehow
  * `(?(<group num>) <yes regex> | <no regex> )`
  * Balancing groups!
  * Flag to toggle traversal into empty territory for non-rectangular
  * Non-greedy matching `*?`, `+?`, `{m,n}?`
  * Match but don't print group
  * Custom directions?
  * Flood fill?
  * `(?<num>)` and `(?R)`
  * `m` flag for maximal matches only, i.e. those which aren't subsets of other matches

# Features which will **not** be implemented

  * Lookbehinds - unnecessary due to rotating and lookaheads
  * Backreferences - doesn't make much sense in 2D
 
# Design questions
## Pending
  * Should group capturing behaviour be changed somehow to accomodate for L-bends?

## Answered
* Should `#` set or toggle the no-move flag?
  * Setting makes more sense since there's no real reason why you'd want to set it then unset it.