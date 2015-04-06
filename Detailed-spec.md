# Movement details

The match pointer starts off facing rightward with the no-move flag set (but not the no-slip flag). Movement is updated before matching a char.

This is to make it seem as though the match pointer simply moves after a match, but allows the match pointer to change directions, etc. before moving. For example,

    a>b

matches

    a
    b

because when `>` is executed, the match pointer is still on the `a`, and only moves when it needs to match the `b`.