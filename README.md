*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 09

## Description

Last module of the C++ series at 42. Three programs, each using a different standard container: a Bitcoin price calculator, a calculator in reverse Polish notation, and the Ford-Johnson sorting algorithm.

**What it covers:** choosing a container, parsing and validating input, algorithms that minimise comparisons, measuring time.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `btc` | Reads amounts of bitcoin by date and multiplies them by the exchange rate of that day, or of the closest earlier date. Uses `std::map`. |
| `ex01` | `RPN` | Evaluates an expression in reverse Polish notation and detects overflows and divisions by zero. Uses `std::list`. |
| `ex02` | `PmergeMe` | Sorts positive integers with the Ford-Johnson merge-insertion algorithm, with `std::vector` then `std::deque`, and compares the times. |

### Technical choices

- **Insertion order:** `PmergeMe` inserts the smaller elements in groups that end at the Jacobsthal numbers (3, 5, 11, 21...), which keeps the number of comparisons low.
- **Duplicates:** the subject leaves the choice open. Here they are refused with an error.
- **Tests:** run `bash tests/test_RPN_overflow.sh` in `ex01` and `bash tests/test_PmergeMe.sh` in `ex02`, after `make`.

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp09.git
cd cpp09/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
42
$ ./PmergeMe 3 5 9 7 4
Before: 3 5 9 7 4
After: 3 4 5 7 9
Time to process a range of 5 elements with std::vector: 10.000 us
Time to process a range of 5 elements with std::deque: 14.000 us
```

## Resources

- Donald E. Knuth, *The Art of Computer Programming*, volume 3, section 5.3.1 (merge insertion)
- [Merge-insertion sort](https://en.wikipedia.org/wiki/Merge-insertion_sort)
- [Reverse Polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation)
- [cppreference: containers library](https://en.cppreference.com/w/cpp/container)
- [Subject of the module](en.subject.cpp09.pdf) (PDF)

### How AI was used

- Project setup: creating the folders, empty files and Makefiles of exercises 01 and 02 ([prompt](create%20c++%20dirs%20and%20files.md)).
- Review: checking exercises 01 and 02 against the subject, without rewriting the code ([ex01](ex01/REVIEW_PROMPT.md), [ex02](ex02/REVIEW_PROMPT.md)).
- Algorithm: checking the logic of the merge-insertion sort and asking how to pass the main chain between recursive steps ([prompt](ex02/IA%20prompt%20to%20check%20the%20algo.md)).
- This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
