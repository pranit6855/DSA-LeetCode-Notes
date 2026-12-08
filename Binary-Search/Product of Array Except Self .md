# Product of Array Except Self | LeetCode

**Topic:** Arrays, Prefix Product, Suffix Product  
**Difficulty:** Medium  
**Approach:** Prefix + Suffix Product

## Problem

Given an integer array `nums`, return an array `output` where `output[i]` contains the product of all elements except `nums[i]`.

**Constraints:**
- Must run in O(n) time.
- Division is not allowed.
- The product is guaranteed to fit in a 32-bit integer.

## Example

```cpp
Input:  nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

For each index:
- Index 0: 2 × 3 × 4 = 24
- Index 1: 1 × 3 × 4 = 12
- Index 2: 1 × 2 × 4 = 8
- Index 3: 1 × 2 × 3 = 6

## 1. Brute Force Approach

For every index, traverse the entire array and multiply all elements except the current element.

**Time Complexity:** O(n²)  
**Space Complexity:** O(1), excluding output.

This approach is inefficient for large arrays.

## 2. Optimised Approach: Prefix + Suffix Product

### Core Idea

For every index:

`output[i] = Prefix Product × Suffix Product`

- **Prefix:** Product of all elements to the left of the current index.
- **Suffix:** Product of all elements to the right of the current index.

Instead of calculating the product repeatedly, we maintain running prefix and suffix products.

### Step 1: Initialise

```cpp
vector<int> output(n, 1);
int prefix = 1;
```

We initialise prefix with `1` because the first index has no elements on its left. The product of an empty set is considered 1.

### Step 2: Calculate Prefix Products

```cpp
for(int i = 0; i < n; i++) {
    output[i] = prefix;
    prefix *= nums[i];
}
```

**Important:**
- First store the current prefix in `output[i]`.
- Then update prefix by multiplying it with `nums[i]`.

Example:

```text
nums   = [1, 2, 3, 4]
output = [1, 1, 2, 6]
```

### Step 3: Calculate Suffix Products

```cpp
int suffix = 1;

for(int i = n - 1; i >= 0; i--) {
    output[i] *= suffix;
    suffix *= nums[i];
}
```

We traverse from right to left.

- Multiply the existing prefix product by suffix.
- Update suffix for the next iteration.

After this step:

```text
output = [24, 12, 8, 6]
```

## Complete C++ Solution

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = nums.size();
        vector<int> output(n, 1);

        // Step 1: Prefix Product
        int prefix = 1;

        for(int i = 0; i < n; i++) {
            output[i] = prefix;
            prefix *= nums[i];
        }

        // Step 2: Suffix Product
        int suffix = 1;

        for(int i = n - 1; i >= 0; i--) {
            output[i] *= suffix;
            suffix *= nums[i];
        }

        return output;
    }
};
```

## Dry Run

Input:

```text
nums = [2, 3, 4, 5]
```

**After Prefix Traversal:**

```text
output = [1, 2, 6, 24]
```

**After Suffix Traversal:**

| Index | Prefix | Suffix | Final Product |
|---|---:|---:|---:|
| 0 | 1 | 60 | 60 |
| 1 | 2 | 20 | 40 |
| 2 | 6 | 5 | 30 |
| 3 | 24 | 1 | 24 |

Final Output:

```text
[60, 40, 30, 24]
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Two traversals of the array |
| Auxiliary Space | O(1) | Only prefix and suffix variables |
| Output Space | O(n) | Required output array |

## Important Edge Cases

**1. Array containing zero**

```text
Input:  [1, 2, 0, 4]
Output: [0, 0, 8, 0]
```

**2. Array containing two zeros**

```text
Input:  [0, 2, 0, 4]
Output: [0, 0, 0, 0]
```

The prefix and suffix approach handles zeros automatically.

## Interview Takeaways

1. Identify repeated calculations in brute force.
2. Think about reusing previously calculated products.
3. Separate left-side and right-side calculations.
4. Store prefix products in the output array.
5. Traverse backwards to calculate suffix products.
6. Avoid division completely.

**Key Pattern:** Prefix + Suffix is useful when an answer depends on all elements except the current index.

**Final Complexity:** O(n) Time | O(1) Auxiliary Space.
