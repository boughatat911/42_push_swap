# Push Swap

A sorting algorithm project that sorts integers using two stacks with a limited set of operations. Part of the 42 school curriculum.

## Description

Push Swap uses two stacks (A and B) to sort integers. You are only allowed to use a specific set of operations to manipulate the stacks, making it an exercise in algorithm design and optimization.

## Operations

| Operation | Description |
|-----------|-------------|
| **sa** | Swap the first 2 elements of stack A |
| **sb** | Swap the first 2 elements of stack B |
| **ss** | sa and sb at the same time |
| **pa** | Push the first element of B to the top of A |
| **pb** | Push the first element of A to the top of B |
| **ra** | Rotate stack A (shift up all elements) |
| **rb** | Rotate stack B |
| **rr** | ra and rb at the same time |
| **rra** | Reverse rotate stack A (shift down all elements) |
| **rrb** | Reverse rotate stack B |
| **rrr** | rra and rrb at the same time |

## Project Structure

```
├── Mandatory/           # Main push_swap program
│   ├── push_swap.c      # Entry point
│   ├── parsing.c        # Input parsing & validation
│   ├── sort/            # Sorting algorithms
│   │   ├── algo.c       # Main chunk-based algorithm
│   │   ├── sorting.c    # Small stack sorts (2, 3, 5 elements)
│   │   └── op_1.c, op_2.c, op_3.c  # Stack operations
│   └── utils/           # Helper functions
└── Bonus/               # Checker program
    ├── checker.c        # Validates operations
    ├── op/              # Stack operations
    └── utils/           # Parsing, get_next_line, etc.
```

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/42_push_swap.git
cd 42_push_swap
make
```

## Usage

### Push Swap (Mandatory)

Sort integers and print the operations to stdout:

```bash
./push_swap 4 2 1 5 3
# or with quoted string
./push_swap "4 2 1 5 3"
```

### Checker (Bonus)

Validate that operations correctly sort the input. Pipe operations from push_swap:

```bash
./push_swap 4 2 1 5 3 | ./checker 4 2 1 5 3
# Output: OK (if sorted) or KO (if not)
```

Or provide operations via stdin:

```bash
./checker 4 2 1 5 3
# Type operations (ra, pb, sa, etc.) then Ctrl+D
```

## Building

| Command | Description |
|---------|-------------|
| `make` | Build push_swap |
| `make bonus` | Build checker |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and executables |
| `make re` | Rebuild from scratch |

## Algorithm

- **2 elements**: Single swap (sa)
- **3 elements**: Optimized 3-element sort with minimal operations
- **5 elements**: Dedicated sort for small stacks
- **Larger stacks**: Chunk-based algorithm using index partitioning to push elements to stack B in ranges, then push back in sorted order

## Requirements

- C compiler (gcc/clang)
- Unix-like environment

## Author

[nbougrin](https://profile.intra.42.fr/users/nbougrin) — 42 School
