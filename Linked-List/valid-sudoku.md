# LeetCode 36: Valid Sudoku

**Difficulty:** Medium  
**Topic:** Array, Hashing, Matrix

## Problem

Given a 9×9 Sudoku board, determine whether it is valid.

A Sudoku board is valid when:

1. Each row contains no repeated digits from 1 to 9.
2. Each column contains no repeated digits from 1 to 9.
3. Each of the nine 3×3 sub-boxes contains no repeated digits from 1 to 9.

**Note:** Empty cells represented by `'.'` are ignored. We only need to validate the existing numbers, not solve the Sudoku.

---

## Approach: Using 2D Boolean Arrays

We use three 2D boolean arrays to track previously visited numbers.

```cpp
bool rows[9][9] = {};
bool cols[9][9] = {};
bool boxes[9][9] = {};
```

- `rows[9][9]` tracks numbers present in each row.
- `cols[9][9]` tracks numbers present in each column.
- `boxes[9][9]` tracks numbers present in each 3×3 box.

Initially, all values are `false`.

### 1. Traverse the Sudoku Board

Use nested loops to visit every cell.

```cpp
for (int i = 0; i < 9; i++) {
    for (int j = 0; j < 9; j++) {
```

- `i` represents the row.
- `j` represents the column.

### 2. Skip Empty Cells

```cpp
if (board[i][j] == '.') {
    continue;
}
```

Empty cells are ignored using `continue`.

### 3. Convert Character into Array Index

```cpp
int num = board[i][j] - '1';
```

Sudoku digits are characters from `'1'` to `'9'`, but array indexing starts from 0.

| Character | Array Index |
|---|---:|
| '1' | 0 |
| '2' | 1 |
| '3' | 2 |
| '5' | 4 |
| '9' | 8 |

Example:

```cpp
'5' - '1' = 4
```

### 4. Calculate the 3×3 Box Index

```cpp
int box = (i / 3) * 3 + (j / 3);
```

This formula identifies which of the nine 3×3 boxes contains the current cell.

Example:

```cpp
i = 4;
j = 5;

box = (4 / 3) * 3 + (5 / 3);
box = 1 * 3 + 1;
box = 4;
```

The current cell belongs to box index `4`.

### 5. Check for Duplicates

```cpp
if (rows[i][num] || cols[j][num] || boxes[box][num]) {
    return false;
}
```

We check three conditions:

- `rows[i][num]` checks whether the number already exists in the current row.
- `cols[j][num]` checks whether the number already exists in the current column.
- `boxes[box][num]` checks whether the number already exists in the current 3×3 box.

If any condition is `true`, a duplicate exists and we return `false`.

### 6. Mark the Number as Visited

```cpp
rows[i][num] = true;
cols[j][num] = true;
boxes[box][num] = true;
```

If no duplicate is found, mark the number as present in all three tracking arrays.

After checking every cell, return `true`.

---

## Complete C++ Solution

```cpp
class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {

        bool rows[9][9] = {};
        bool cols[9][9] = {};
        bool boxes[9][9] = {};

        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {

                if (board[i][j] == '.') {
                    continue;
                }

                int num = board[i][j] - '1';

                int box = (i / 3) * 3 + (j / 3);

                if (rows[i][num] || cols[j][num] || boxes[box][num]) {
                    return false;
                }

                rows[i][num] = true;
                cols[j][num] = true;
                boxes[box][num] = true;
            }
        }

        return true;
    }
};
```

---

## Dry Run

Suppose the current cell contains `'5'`.

```cpp
i = 2;
j = 4;

num = board[i][j] - '1';  // 4

box = (i / 3) * 3 + (j / 3);  // 1
```

The following positions are checked:

```cpp
rows[2][4];
cols[4][4];
boxes[1][4];
```

If all three are `false`, mark them as `true`.

If any one is already `true`, return `false`.

---

## Complexity Analysis

**Time Complexity: O(1)**

We traverse exactly 9 × 9 = 81 cells. Since the board size is fixed, the time complexity is O(1).

**Space Complexity: O(1)**

We use three fixed-size 9×9 boolean arrays. Their size does not depend on the input.

---

## Important Things to Remember

1. `i` represents the row and `j` represents the column.
2. `board[i][j] - '1'` converts a Sudoku character into a zero-based index.
3. `(i / 3) * 3 + (j / 3)` identifies the 3×3 box.
4. `||` checks whether a duplicate exists in any of the three locations.
5. `continue` skips empty cells.
6. `return false` means a duplicate was found.
7. `return true` means the entire board passed validation.

## Common Mistakes

- Using `3×3` arrays instead of `9×9` tracking arrays.
- Checking the original `board` instead of the tracking arrays.
- Forgetting to convert digits into zero-based indices.
- Confusing `box` (the current box index) with `boxes` (the tracking array).
- Forgetting to mark the visited number as `true`.

**Key Takeaway:** Use three boolean arrays to independently track duplicate numbers in rows, columns and 3×3 boxes.
