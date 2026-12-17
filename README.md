# DNA Sequence Pattern Matching Using KMP Algorithm

## 1. Introduction

This project implements the Knuth–Morris–Pratt (KMP) string matching algorithm to find all occurrences of a given DNA pattern in both linear and circular DNA sequences.

The DNA sequence consists of four characters: A, C, G, and T. The program reads input from a file and displays all matching starting indices using 0-based indexing.

Additionally, the Rabin–Karp algorithm is studied and compared with KMP based on matching techniques, time complexity, and space complexity.

## 2. Problem Analysis

The objective of this problem is to find all occurrences of a given DNA pattern in both linear and circular DNA sequences using the KMP algorithm.

The DNA sequence and pattern are read from an input file. KMP uses an LPS (Longest Prefix Suffix) array to reduce unnecessary character comparisons and efficiently identify matching positions, including overlapping occurrences.

For circular matching, the sequence is logically extended by repeating its initial characters to detect patterns that cross the end and beginning of the sequence.

Finally, the program displays all starting indices in ascending order using 0-based indexing or prints "Not Found" if no match exists.

## 3. Solution Approach

1. Read the DNA sequence and pattern from the input file (`input.txt`).
2. Construct the LPS (Longest Prefix Suffix) array for the pattern.
3. Apply the KMP algorithm to find all pattern occurrences in the linear DNA sequence.
4. For circular matching, logically extend the sequence to length `n + m - 1` using the modulo operator.
5. Record all matching starting indices, including overlapping occurrences.
6. Print the indices in ascending order. If no match is found, print "Not Found".
7. Finally, compare KMP with Rabin–Karp based on matching techniques, time complexity, and space complexity.

## 4. Algorithm Used

### Knuth–Morris–Pratt (KMP)

KMP is an efficient string matching algorithm that uses an LPS array to avoid unnecessary character comparisons.

**Main Steps:**
- Generate the LPS array for the given pattern.
- Compare the pattern with the DNA sequence.
- If a mismatch occurs, use the LPS array to shift the pattern efficiently.
- Record every complete match.
- Continue searching to find overlapping occurrences.

### Circular Pattern Matching

For circular matching, the sequence is logically extended to `n + m - 1` characters. The modulo operator (`%`) allows the program to access characters from the beginning after reaching the end of the sequence.

## 5. Input Format

The input is provided through a file named `input.txt`.

Example:

```text
ATATAT
ATA
```

The first line contains the DNA sequence, and the second line contains the pattern.

## 6. Expected Output

### Case 1

**Input:**
```text
ATATAT
ATA
```

**Output:**
```text
Linear Matching: 0 2
Circular Matching: 0 2 4
```

### Case 2

**Input:**
```text
ACGT
TAC
```

**Output:**
```text
Linear Matching: Not Found
Circular Matching: 3
```

## 7. Complexity Analysis

The KMP algorithm is used for both linear and circular DNA pattern matching.

**Time Complexity:**
- LPS array construction: O(m)
- Linear pattern searching: O(n)
- Circular pattern searching: O(n + m)
- Overall time complexity: **O(n + m)**

**Space Complexity:**
- LPS array requires O(m) space.
- No additional extended string is created for circular matching.

Therefore, the overall auxiliary space complexity is **O(m)**.

Where:
- `n` = Length of the DNA sequence.
- `m` = Length of the pattern.

## 8. KMP vs Rabin–Karp Comparison

| Feature | KMP | Rabin–Karp |
|---|---|---|
| Matching Technique | Character comparison | Hash comparison |
| Main Concept | LPS Array | Rolling Hash |
| Best-case Time | O(n + m) | O(n + m) |
| Average Time | O(n + m) | O(n + m) |
| Worst-case Time | O(n + m) | O(nm) |
| Auxiliary Space | O(m) | O(1) |
| Hash Collision | Not applicable | Possible |

**Note:** Rabin–Karp implementation is not required for this project. It is included only for theoretical comparison.

## 9. Discussion

In this experiment, the KMP algorithm was successfully implemented to find all occurrences of a DNA pattern in both linear and circular sequences. The LPS array helped reduce unnecessary character comparisons and efficiently detect overlapping matches.

Circular matching was achieved by logically extending the DNA sequence using the modulo operator. The program produced the expected results for both test cases.

The Rabin–Karp algorithm was also studied and compared with KMP. KMP provides guaranteed linear time complexity, while Rabin–Karp uses hashing and may face hash collisions.

Overall, this experiment helped us understand efficient string matching techniques and their applications in DNA sequence analysis.

## 10. Conclusion

In this experiment, the KMP algorithm was successfully implemented to find DNA pattern occurrences in both linear and circular sequences. The program efficiently detected all matches, including overlapping occurrences. We also studied the Rabin–Karp algorithm and compared its performance with KMP. Through this experiment, we gained practical knowledge of string matching algorithms, their complexity, and their applications in DNA sequence analysis.

## 11. Technologies Used

- Programming Language: C
- Algorithm: Knuth–Morris–Pratt (KMP)
- Input Method: File Handling
- IDE: Visual Studio Code
- Compiler: GCC

## 12. How to Run the Project

**Step 1:** Save the C source code as `main.c`.

**Step 2:** Create an input file named `input.txt` in the same directory.

**Step 3:** Put the DNA sequence and pattern into `input.txt`.

**Step 4:** Open the terminal and compile the program:

```bash
gcc main.c -o main
```

**Step 5:** Run the program.

For Windows:

```bash
.\main.exe
```

For Linux/macOS:

```bash
./main
```

## 13. Project Outcome

The project successfully demonstrates:

- Linear DNA pattern matching using KMP.
- Circular DNA pattern matching using KMP.
- Detection of overlapping pattern occurrences.
- Display of all matching indices using 0-based indexing.
- Theoretical comparison between KMP and Rabin–Karp algorithms.

---

**Project Title:** DNA Sequence Pattern Matching Using KMP Algorithm

**Language:** C

**Course Topic:** Design and Analysis of Algorithms (DAA)
