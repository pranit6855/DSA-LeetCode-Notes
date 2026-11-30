# 59. Contains Duplicate

**Difficulty:** Easy  
**Topic:** Arrays, Sorting, Brute Force  
**Platform:** LeetCode / OneBy7

## 1. Problem Statement

Given an integer array `nums`, return `true` if any value appears at least twice. Return `false` if every element is distinct.

### Examples

**Example 1**

```cpp
Input: nums = [4, -7, 12, 0, -7, 9]
Output: true
```

Explanation: `-7` appears twice.

**Example 2**

```cpp
Input: nums = [8, 3, -2, 15, 6]
Output: false
```

Explanation: All elements are unique.

**Example 3**

```cpp
Input: nums = [-1000000000, 1000000000, -1000000000]
Output: true
```

Explanation: `-1000000000` appears twice.

## 2. Approach 1: Brute Force

### Logic

- Traverse the array using two loops.
- Compare every element with the elements after it.
- If two elements are equal, return `true`.
- If no duplicate is found, return `false`.

### C++ Code

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {

        for(int i = 0; i < nums.size(); i++) {

            for(int j = i + 1; j < nums.size(); j++) {

                if(nums[i] == nums[j]) {
                    return true;
                }
            }
        }

        return false;
    }
};
```

### Dry Run

Input:

```cpp
nums = [4, 7, 2, 7]
```

| i | j | Comparison | Result |
|---|---|---|---|
| 0 | 1 | 4 == 7 | False |
| 0 | 2 | 4 == 2 | False |
| 0 | 3 | 4 == 7 | False |
| 1 | 2 | 7 == 2 | False |
| 1 | 3 | 7 == 7 | True |

Duplicate found. Return `true`.

### Complexity

- Time Complexity: O(n²)
- Space Complexity: O(1)

## 3. Approach 2: Sorting + Comparison

### Logic

Sorting places equal elements next to each other.

1. Sort the array.
2. Traverse the array from index 1.
3. Compare the current element with the previous element.
4. If both are equal, return `true`.
5. If the loop completes, return `false`.

### C++ Code

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {

        sort(nums.begin(), nums.end());

        for(int i = 1; i < nums.size(); i++) {

            if(nums[i] == nums[i - 1]) {
                return true;
            }
        }

        return false;
    }
};
```

### Dry Run

Input:

```cpp
nums = [4, 7, 2, 7]
```

After sorting:

```cpp
nums = [2, 4, 7, 7]
```

Now compare adjacent elements:

| i | nums[i-1] | nums[i] | Result |
|---|---|---|---|
| 1 | 2 | 4 | Different |
| 2 | 4 | 7 | Different |
| 3 | 7 | 7 | Duplicate found |

Output:

```cpp
true
```

### Complexity

- Sorting: O(n log n)
- Traversal: O(n)
- Total Time: O(n log n)
- Auxiliary Space: Depends on the sorting implementation.

**Note:** Sorting changes the original array order.

## 4. Approach Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Sorting | O(n log n) | Depends on sorting |

## 5. Important Edge Cases

| Input | Output | Reason |
|---|---|---|
| `[1]` | false | Only one element |
| `[1, 1]` | true | Duplicate exists |
| `[1, 2, 3, 4]` | false | All unique |
| `[2, 2, 2]` | true | Multiple duplicates |
| `[-1, -2, -1]` | true | Negative duplicate |
| `[0, 1, -1]` | false | All unique |

## 6. Key Learnings

1. Brute force compares every pair of elements.
2. Sorting brings duplicate elements together.
3. After sorting, checking adjacent elements is sufficient.
4. Two nested loops give O(n²) time complexity.
5. Sorting improves the time complexity to O(n log n).
6. Always consider whether modifying the original array is allowed.

## 7. Interview Questions

**Q1. Why do we compare adjacent elements after sorting?**

Because sorting places equal elements next to each other. Therefore, if a duplicate exists, at least one adjacent pair will be equal.

**Q2. Can we solve this using two nested loops?**

Yes. It is the brute force approach with O(n²) time complexity.

**Q3. Does sorting change the original array?**

Yes. `sort(nums.begin(), nums.end())` modifies the original array.

**Q4. What is the time complexity of sorting?**

O(n log n) for the standard sorting algorithm.

## Final Approach

For this problem, we use **Sorting + Two Pointers / Adjacent Comparison**.

It is easier to understand and has O(n log n) time complexity.

**LeetCode Status:** Accepted when submitted with the sorting approach.
