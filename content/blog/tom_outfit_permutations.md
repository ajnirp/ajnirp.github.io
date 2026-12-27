+++
title = "How many ways can Tom get dressed?"
date = 2026-12-26
+++

Every month the Canadian Mathematical Society publishes [Crux Mathematicorum](https://cms.math.ca/publications/crux/), a collection of excellent math puzzles for secondary school and undergraduate students. In this post I'll discuss a fun problem from Vol. 52 No. 9 - **MA392**. You can read the issue online or download it [here](https://cms.math.ca/publications/crux/issue/?volume=52&issue=9). Here's the problem:

<div role="highlight">Every day Tom puts on his socks, shoes, shirt, and pants. Of course he has to put his left sock on before his left shoe, and his right sock before his right shoe. He also must put on his pants before he puts on either shoe. Otherwise he can put these six articles on in any order. In how many orders can he do this?</div>

Let's solve it.

Right away you might notice that we can ignore the shirt to start with, because it's not part of any constraint. Any valid arrangement of socks, shoes and pants will have {{ katex(body="6") }} "gaps" into which the shirt can go. So we count the number of valid arrangements without the shirt, and then multiply by{{ katex(body="6") }} to get our final answer.

Next, let's ignore the pants for just a second. Two socks and two shoes make four objects total, so we have a total of {{ katex(body="4! = 24") }} ways to arrange them. But since the left sock always precedes the left shoe, we should divide by {{ katex(body="2") }}, otherwise we count each valid arrangement exactly twice instead of once. We should also do the same for the right shoe, and this yields {{ katex(body="24 \div 4 = 6") }} ways to wear the two socks and two shoes. We can arrive at the same number in a different manner:

1. Both socks first, then both shoes. There are {{ katex(body="4") }} ways to do so, because we can permute the {{ katex(body="2") }} shoes among themselves in {{ katex(body="2!") }} ways, and the {{ katex(body="2") }} socks among themselves in {{ katex(body="2!") }} ways, which sums to {{ katex(body="4") }}.
1. One sock, then the shoe for that sock, then the other sock, then the shoe for that sock. There are only {{ katex(body="2") }} ways to do so, because we can permute the {{ katex(body="2") }} sock-shoe pairs among themselves in {{ katex(body="2!") }} ways.

As expected, these arrangements sum to {{ katex(body="4 + 2 = 6") }}.

It's useful to count in the second manner because the number of "gaps" for the pants are different:

1. Both socks first, then both shoes: there are {{ katex(body="3") }} gaps for the pants, since there are {{ katex(body="2") }} items _before_ the first shoe, and the pants can be inserted in any of the {{ katex(body="2 + 1 = 3") }} gaps created by those {{ katex(body="2") }} items. There were {{ katex(body="4") }} valid arrangements here, and when we add in the pants we must multiply by {{ katex(body="3") }}, so we get {{ katex(body="4 \times 3 = 12") }}.
1. One sock, then the shoe for that sock, then the other sock, then the shoe for that sock. Here there are only {{ katex(body="1 + 1 = 2") }} gaps _before_ the first shoe is worn. As above, there were {{ katex(body="2") }} valid arrangements, and when we add in the pants we must multiply by {{ katex(body="2") }}, the number of gaps, and we get {{ katex(body="2 \times 2  = 4") }}.

Adding these up, we get {{ katex(body="12 + 4 = 16") }}. And these {{ katex(body="5") }} items create {{ katex(body="5 + 1 = 6") }} gaps, and so when we add in the shirt, we get {{ katex(body="16 \times 6 = 96") }} arrangements, which is our answer!

To double-check our answer, we can brute-force a solution to the puzzle:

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
    if pos_a > pos_c or pos_b > pos_d or pos_f > pos_c or pos_f > pos_d:
        continue
    result += 1
print(result)
```

Running this we get {{ katex(body="96") }}, as expected!