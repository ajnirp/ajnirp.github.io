+++
title = "How many ways can Tom get dressed?"
date = 2026-12-26
+++

## Introduction

Every month the Canadian Mathematical Society publishes [Crux Mathematicorum](https://cms.math.ca/publications/crux/), a collection of excellent math puzzles for secondary school and undergraduate students. In this post I'll discuss a fun problem from Vol. 52 No. 9 - **MA392**. You can read the issue online or download it [here](https://cms.math.ca/publications/crux/issue/?volume=52&issue=9). Here's the problem:

<div role="highlight">Every day Tom puts on his socks, shoes, shirt, and pants. Of course he has to put his left sock on before his left shoe, and his right sock before his right shoe. He also must put on his pants before he puts on either shoe. Otherwise he can put these six articles on in any order. In how many orders can he do this?</div>

Let's solve it.

## Case-by-case analysis

Right away you might notice that we can ignore the shirt to start with, because it's not part of any constraint. Any valid arrangement of socks, shoes and pants will have {{ katex(body="6") }} "slots" into which the shirt can go. So we count the number of valid arrangements without the shirt, and then multiply by {{ katex(body="6") }} to get our final answer.

Next, let's ignore the pants for just a second. Two socks and two shoes make four objects total, so we have a total of {{ katex(body="4! = 24") }} ways to arrange them. But since the left sock always precedes the left shoe, we should divide by {{ katex(body="2") }}, otherwise we count each valid arrangement exactly twice instead of once. We should also do the same for the right shoe, and this yields {{ katex(body="24 \div 4 = 6") }} ways to wear the two socks and two shoes.

We can arrive at the same number in a different manner:

1. Both socks first, then both shoes. There are {{ katex(body="4") }} ways to do so, because we can permute the {{ katex(body="2") }} shoes among themselves in {{ katex(body="2!") }} ways, and the {{ katex(body="2") }} socks among themselves in {{ katex(body="2!") }} ways, which sums to {{ katex(body="4") }}.
1. One sock, then the shoe for that sock, then the other sock, then the shoe for that sock. There are only {{ katex(body="2") }} ways to do so, because we can permute the {{ katex(body="2") }} sock-shoe pairs among themselves in {{ katex(body="2!") }} ways.

As expected, these arrangements sum to {{ katex(body="4 + 2 = 6") }}.

Is there any advantage to counting in the second manner? Yes — the number of "slots" for the pants are different:

1. Both socks first, then both shoes: there are {{ katex(body="3") }} slots for the pants, since there are {{ katex(body="2") }} items _before_ the first shoe, and the pants can be inserted in any of the {{ katex(body="2 + 1 = 3") }} slots created by those {{ katex(body="2") }} items. There were {{ katex(body="4") }} valid arrangements here, and when we add in the pants we must multiply by {{ katex(body="3") }}, so we get {{ katex(body="4 \times 3 = 12") }}.
1. One sock, then the shoe for that sock, then the other sock, then the shoe for that sock. Here there are only {{ katex(body="1 + 1 = 2") }} slots _before_ the first shoe is worn. As above, there were {{ katex(body="2") }} valid arrangements, and when we add in the pants we must multiply by {{ katex(body="2") }}, the number of slots, and we get {{ katex(body="2 \times 2  = 4") }}.

Adding these up, we get {{ katex(body="12 + 4 = 16") }}. And these {{ katex(body="5") }} items create {{ katex(body="5 + 1 = 6") }} slots, and so when we add in the shirt, we get {{ katex(body="16 \times 6 = 96") }} arrangements, which is our answer!

## Programmatic verification

To double-check our answer, we can brute-force a solution to the puzzle. Here's some Python code to do so.

```python
# Returns a list of all permutations of a string.
def permutations(s: str) -> list[str]:
    def helper(ls: list[str], idx: int, acc: list[str]):
        # Stopping condition.
        if idx == len(ls):
            item = ''.join(ls)
            acc.append(item)
            return
        
        # Don't swap anything.
        helper(ls, idx+1, acc)
        
        # Swap the char at the current index with each char ahead of it, then
        # recurse.
        for other_idx in range(idx+1, len(ls)):
            ls[other_idx], ls[idx] = ls[idx], ls[other_idx]
            helper(ls, idx+1, acc)
            # Undo the swap for the next iteration.
            ls[other_idx], ls[idx] = ls[idx], ls[other_idx]
    acc = []
    ls = list(s)
    helper(ls, 0, acc)
    return acc

# A, B = left and right sock
# C, D = left and right shoe
# E = shirt
# F = pant
# A comes before C
# B comes before D
# F comes before C
# F comes before D
letters = 'ABCDEF'
result = 0
for perm in permutations(letters):
    pos_a, pos_b, pos_c, pos_d, pos_f = [perm.find(char) for char in 'ABCDF']
    # Only count valid permutations.
    result += pos_a < pos_c and pos_b < pos_d and pos_f < pos_c and pos_f < pos_d
print(result)
```

Running this we get {{ katex(body="96") }}, as expected.

To be more efficient with our search, we can use backtracking. Prolog is a natural choice here, because it has backtracking built in:

```prolog
:- use_module(library(clpfd)).

valid_outfit(Vars) :-
    Vars = [Shirt, Pants, LeftSock, RightSock, LeftShoe, RightShoe],
    Vars ins 1..6,
    all_distinct(Vars),
    Pants #< LeftShoe,
    Pants #< RightShoe,
    LeftSock #< LeftShoe,
    RightSock #< RightShoe,
    label(Vars).

count_solutions(Count) :-
    aggregate_all(count, valid_outfit(_), Count).
```

(The `clpfd` library gives us the useful predicates [`ins/2`](https://www.swi-prolog.org/pldoc/doc_for?object=(ins)/2), [`all_distinct/1`](https://www.swi-prolog.org/pldoc/doc_for?object=all_distinct/1) and [`label/1`](https://www.swi-prolog.org/search?for=label%2F1).)

I saved this to a script and opened it in SWI-Prolog, and ran

```prolog
?- count_solutions(N).
N = 96
```

...and got back 96, as expected.

## A cleaner approach

I discussed this problem with a friend and they solved it as I did, via case-by-case analysis. Wondering whether a direct solution existed, they fed the problem to Gemini and got back this elegant solution: {{ katex(body="1 \times 2 \times 2 \times 4 \times 6 = 96") }}.

First, some terminology. Let's use {{ katex(body="H_L") }} to denote the left shoe, and {{ katex(body="S_L") }} to denote the left sock. For the right shoe and sock, we use the subscript {{ katex(body="R") }}. For the pants, we say {{ katex(body="P") }}.

The idea is to place the pants, and then place the most constraining items (the shoes), and then handle the socks and the shirt.

First, there's {{ katex(body="1") }} slot for the pants. Then there are {{ katex(body="2! = 2") }} ways to place the shoes. So we're at {{ katex(body="1 \times 2") }} ways so far.

Now for the socks. The clever idea now is to **first place the sock that matches the first shoe**. Without loss of generality, say that after we placed the pants {{ katex(body="P") }}, the _left_ shoe {{ katex(body="H_L") }} was worn first, so we have {{ katex(body="P H_L H_R") }}. Now we count the number of ways to place the _left_ sock. It's {{ katex(body="2") }}, because the left sock {{ katex(body="S_L") }} either goes before the pants ({{ katex(body="S_L P H_L H_R") }}) or between the pants and the left shoe ({{ katex(body="P S_L H_L H_R") }}). And so we're now at {{ katex(body="1 \times 2 \times 2") }} ways.

Now, for the _other_ sock (in this case, the _right_ sock), there are {{ katex(body="4") }} possible locations. Either we had {{ katex(body="P S_L H_L H_R") }} or we had {{ katex(body="S_L P H_L H_R") }}. In both cases there are {{ katex(body="4") }} slots to place the second (right) sock. Any slot to the left of {{ katex(body="H_R") }} will do. The same logic can be applied if the right shoe {{ katex(body="H_R") }} was worn first. In that case, we'd either have {{ katex(body="P S_R H_R H_L") }} or {{ katex(body="S_R P H_R H_L") }}, and in both cases there would be {{ katex(body="4") }} slots for the left sock {{ katex(body="S_L") }}. Any slot to the left of {{ katex(body="H_L") }} would do.

Whichever shoe was worn first, there will be three items preceding the second shoe, and so there will be {{ katex(body="4") }} slots to place the second sock. This is a beautiful idea: **the number of slots for the second sock do not depend on where the first shoe and first sock were placed**!

We're at {{ katex(body="1 \times 2 \times 2 \times 4 = 16") }} so far.

Finally, we have {{ katex(body="6") }} slots for our shirt, and so we get {{ katex(body="16 \times 6 = 96") }}, as before.

## Adding another constraint

At this point I wondered what the answer would be if we added another constraint. What if Tom prefers to wear his left sock before his right sock? The other constraints remain unchanged.

I came up with a solution using case-by-case analysis, as before. First place {{ katex(body="S_L") }} and then {{ katex(body="S_R") }}. There's only one way to do so. Now place {{ katex(body="H_L") }}, {{ katex(body="H_R") }} and {{ katex(body="P") }}, in that order. We have two choices for  where to place {{ katex(body="H_L") }}:

* {{ katex(body="S_L H_L S_R") }}, which forces {{ katex(body="H_R") }} to be at the very end, giving us {{ katex(body="S_L H_L S_R H_R") }}. This leaves {{ katex(body="2") }} slots for {{ katex(body="P") }}.
* {{ katex(body="S_L S_R H_L") }}. There are now {{ katex(body="2") }} slots for {{ katex(body="H_R") }} (right before {{ katex(body="H_L") }}, or right after it), and once it's placed, there are {{ katex(body="3") }} slots for {{ katex(body="P") }}: right after the two socks, or between the two socks, or before the two socks. So this case yields {{ katex(body="2 \times 3 = 6") }} orders.

Adding in the shirt, we have a total of {{ katex(body="1 \times (2 + 6) \times 6 = 48") }} ways. We can verify this by adding two new predicates to our earlier Prolog program:

```prolog
% ...older code unchanged... %

valid_outfit2(Vars) :-
    Vars = [Shirt, Pants, LeftSock, RightSock, LeftShoe, RightShoe],
    valid_outfit(Vars),     % The old rules must hold...
    LeftSock #< RightSock,  % ...and the left sock must go first.
    label(Vars).

count_solutions2(Count) :-
    aggregate_all(count, valid_outfit2(_), Count).
```

Running it, we get:

```prolog
?- count_solutions2(N).
N = 48
```