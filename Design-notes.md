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

All modifications from the different iterations are merged, with the last modification taking priority.