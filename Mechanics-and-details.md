# Movement

Slip starts out in the top left `(0, 0)` and is initially facing rightward with the no-move modifier enabled. The no-move modifier ensures the current square is matched first before moving, and can be toggled with the `#` instruction.

For an example of what `#` does, compare

    abc\def

which matches

    abc
       def

and

    abc\#def

which matches

    abc
      def

# Match modes

Slip currently only has one match mode — match starting from every square and return all unique matches. Further modes will be added later.