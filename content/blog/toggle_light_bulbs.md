+++
title = "Leetcode 3842: Toggle Light Bulbs"
date = 2026-12-28
+++

Let's solve an easy Leetcode question, [#3842](https://leetcode.com/problems/toggle-light-bulbs/). First, in Python:

```python
class Solution:
    def toggleLightBulbs(self, bulbs: list[int]) -> list[int]:
        on = set()
        for bulb in bulbs:
            if bulb in on:
                on.remove(bulb)
            else:
                on.add(bulb)
        return list(sorted(on))
```

And then in APL:

```apl
{⊂⍤⍋⍛⌷ ∊ ⍴/ {⍺,⍨2|≢⍵}⌸⍵}
```

Let's go through the APL solution step-by-step. The idea is to return a sorted array of elements with odd parity. Our function expects vectors or scalars as input.

First, apply `,` so that we vectorize scalar inputs like `100`.

Make a `k` by `2` table, where `k` is the number of unique elements. The unique elements are in the right column, and the parity of their frequency is in the left column.

```apl
{{⍺,⍨2|≢⍵}⌸,⍵}
```

Replicate along the rows of this `k` by `2` table. The left column is boolean, so we get an array of arrays. The rows with `0` in the left column yield empty arrays, and the rows with `1` in the right column yield vectors (1-element arrays). Each one of those 1-element arrays is an index that has been toggled an odd number of times, meaning it's on when the dust has settled.

```apl
⍴/ {{⍺,⍨2|≢⍵}⌸,⍵}
```

Enlist (`∊`) and then sort (using the idiom `⊂⍤⍋⍛⌷`), and we're done. Shout-out to [APLCart](https://aplcart.info/) for providing the sort idiom. The idea behind that idiom is to enclose the grade (`⊂⍤⍋`) and then use _that_ as indices into the original array (`(⊂⍤⍋))⍵)⌷⍵`, or just `(⊂⍤⍋)⍛⍵`), thanks to the "behind" operator `⍛`.

```apl
{⊂⍤⍋⍛⌷ ∊ ⍴/ {⍺,⍨2|≢⍵}⌸,⍵}
```

And now let's run it on an example input `10 30 20 10`. We expect the result to be `20 30`, because `10` was toggled twice.

```apl
      ]box on -style=max
Was OFF
      {⍺,⍨2|≢⍵}⌸, 10 30 20 10
┌→───┐
↓0 10│
│1 30│
│1 20│
└~───┘
      ⍴/ {⍺,⍨2|≢⍵}⌸, 10 30 20 10
┌→──────────────┐
│ ┌⊖┐ ┌→─┐ ┌→─┐ │
│ │0│ │30│ │20│ │
│ └~┘ └~─┘ └~─┘ │
└∊──────────────┘
      ∊ ⍴/ {⍺,⍨2|≢⍵}⌸, 10 30 20 10
┌→────┐
│30 20│
└~────┘
      ⊂⍤⍋⍛⌷ ∊ ⍴/ {⍺,⍨2|≢⍵}⌸, 10 30 20 10
┌→────┐
│20 30│
└~────┘
```

It works for scalars as well:

```apl
      ⊂⍤⍋⍛⌷∊⍴/{⍺,⍨2|≢⍵}⌸, 42
┌→─┐
│42│
└~─┘
```

We can also shave off a character by observing that we could perform the replication inside the function operand of `⌸`:

```apl
{⊂⍤⍋⍛⌷ ∊ {⊂⍺⍴⍨2|≢⍵}⌸⍵}
```

Note that we then need to perform an additional enclose `⊂` inside the operand so as to ensure we don't accidentally pad with the prototype `0`:

```apl
      ∊ {⍺⍴⍨1≡2|≢⍵}⌸ 10 30 20 10
┌→──────┐
│0 30 20│
└~──────┘
```

Notice how the empty first array was padded with a `0`, which we don't want in our final result.