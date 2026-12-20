# push_swap

Sorts a list of integers using two stacks and a small set of operations, printing as few operations as it can. Includes a checker.

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white) ![1337](https://img.shields.io/badge/1337-42%20Network-000000?logo=42&logoColor=white)

## Operations

| Operation | Effect |
| --- | --- |
| `sa` `sb` `ss` | swap the top two elements of A, B, or both |
| `pa` `pb` | push the top of one stack onto the other |
| `ra` `rb` `rr` | rotate up |
| `rra` `rrb` `rrr` | rotate down |

## Approach

- Values are replaced by their rank, so the algorithm works on `0..n-1`
- Dedicated routines for 2, 3 and 5 numbers
- Larger inputs: elements are pushed to B in chunks, then brought back to A from the largest down

## Project structure

```
Mandatory/
  parsing.c     input validation
  sort/         operations and sorting strategies
  utils/        linked list and string helpers
Bonus/          checker program
```

## Build and run

```bash
git clone https://github.com/boughatat911/42_push_swap.git
cd 42_push_swap
make            # ./push_swap
make bonus      # ./checker
```

```bash
ARG="4 67 3 87 23"
./push_swap $ARG
./push_swap $ARG | ./checker $ARG    # OK or KO
./push_swap $ARG | wc -l             # number of operations
```

Invalid input, such as a non-number or a duplicate, prints `Error`.

## Author

[Naoufal Bougrine](https://github.com/boughatat911) ([nbougrin](https://profile.intra.42.fr/users/nbougrin))
