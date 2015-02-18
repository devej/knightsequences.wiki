# Knight Sequences

Pictured below is a keypad:

    A B C D E
    F G H I J
    K L M N O
      1 2 3

We want to find all 10-key sequences that can be keyed into the keypad in the following manner:
* The initial key-press can be any of the keys.
* Each subsequent key-press must be a _knight move_ from the previous key-press.
* There can be at most 2 vowels in the sequence.

A knight move is made in one of the following ways:

1. Move two steps horizontally and one step vertically.
1. Move two steps vertically and one step horizontally.

There is no wrapping allowed on a knight move.

Your program should first write the number of valid 10-key sequences on a single line to standard out.