+++
title = "Draw an X in APL"
date = 2027-01-01
draft = true
+++

## Problem

Happy New Year! Let's solve the 10th question of the Dyalog APL challenge **2026.4**: "X Marks the Spot". The problem statement is:

> Write a function that takes a size as right argument and draws a large X of that size. Use backslash symbols (\) and slash symbols (/) for the diagonals:

```
      {answer} 4
\  /
 \/ 
 /\ 
/  \
```

> When your function is given an odd number as argument, then the diagonals meet in a single letter. Put an X there:

```
      {answer} 5
\   /
 \ / 
  X  
 / \ 
/   \
```

## An APL solution

The Dyalog challenge problems are structured as a series of 9 leading questions followed by the 10th question. Solving the 10th problem typically requires synthesizing a solution that uses the ideas behind the solutions to the first 9. The leading questions in this challenge were about generating an identity matrix, checking palindromeness, and indexing into a string, so after some thought I came up with this solution:

```apl
{' \/X'[1+(⊢+⌽⍤(2∘×))(⍵ ⍵)⍴1,⍵⍴0]}
```

The idea is to generate an identity table with `(⍵ ⍵)⍴1,⍵⍴0`, then add it to a doubled-then-flipped version of itself, then add `1` to each cell — this is the effect of `1+(⊢+⌽⍤(2∘×))`.

This yields a numeric table representing our desired structure:

* Non-diagonal elements are `1`.
* The northwest-southeast diagonal elements are `2`.
* The northeast-southwest diagonal elements are `3`.
* If the diagonals intersect, that cell equals `4`.

From here it's just a matter of indexing into the string `' \/X'`, and we're done.

We can also get rid of the operators and instead write

```apl
{' \/X'[{1+⍵+2×⌽⍵}(⍵ ⍵)⍴1,⍵⍴0]}
```

which I don't like as much because of the nested `⍵`. It does use fewer characters though!

Of course, we should remember to check for edge cases:

```apl
      {' \/X'[1+(⊢+⌽⍤(2∘×))(⍵ ⍵)⍴1,⍵⍴0]}1
X
```

For the input `1` we get back a singular `X`, as X-pected.

## A Python solution

In Python you could do something like this:

```python
def make_x_table(n):
    result = [[' ' for _ in range(n)] for _ in range(n)]
    for i in range(n):
        result[i][i] = '\\'
    for i in range(n):
        result[i][n-i-1] = '/'
    if n%2 == 1:
        result[n//2][n//2] = 'X'
    return result

def print_table(t):
    for r in t:
        print(''.join(r))
```

Marginally more readable, IMO. Explicit loop iteration doesn't look as elegant as tacit array operations!