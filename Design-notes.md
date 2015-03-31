# Features which will **not** be implemented

  * Lookbehinds - unnecessary due to rotating and lookaheads
  * Backreferences - doesn't make much sense in 2D
 
# Design questions
## Pending
  * Should group capturing behaviour be changed somehow to accomodate for L-bends?

## Answered
* Should `#` set or toggle the no-move flag?
  * Setting makes more sense since there's no real reason why you'd want to set it then unset it.