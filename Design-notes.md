# If statements

    (x (<rest of code>)) | ([^x] (?1))

To do: Check recursion numbering

# Duplicating chars

    #.

No-move, then match current char to push it to stack. Need write with pop and write without pop.

# What if groups were stacks?

* Can use for balancing groups
* Can use for writing chars - need command for selecting group to operate on?
* `(?_(n) ... )` can check length of stack

# Board modification

When matching from all positions, the board can be modified between runs. The modified board will then be passed to the next run. For example, replacing `a`s with `x`s:

    banana -> bxnana -> bxnxna -> bxnxnx

Of course, this could give funky results if the modified board now satisifies the regex in a way the original board didn't, e.g. replacing `ab` with `aa`:

    abbb -> aabb -> aaab

Things work in a left-to-right, top-to-bottom reading order, and only starting positions present in the original board are checked. For example, replacing `ab` with `bb` in

    aaab

would merely result in

    aabb