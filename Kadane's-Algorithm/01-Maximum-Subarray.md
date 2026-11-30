# Kadane's Algorithm

## Problem: Maximum Subarray (LeetCode 53)

Find the contiguous subarray with the largest sum.

### Approach

At every index, we have two choices:

1. Start a new subarray from the current element.
2. Add the current element to the existing subarray.

Choose whichever gives the maximum sum.

### C++ Code

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int currSum = nums[0];
        int maxSum = nums[0];

        for(int i = 1; i < nums.size(); i++) {
            currSum = max(nums[i], currSum + nums[i]);
            maxSum = max(maxSum, currSum);
        }

        return maxSum;
    }
};
```

### Dry Run

Input:
`[-2, 1, -3, 4, -1, 2, 1, -5, 4]`

| Element | currSum | maxSum |
|---|---:|---:|
| -2 | -2 | -2 |
| 1 | 1 | 1 |
| -3 | -2 | 1 |
| 4 | 4 | 4 |
| -1 | 3 | 4 |
| 2 | 5 | 5 |
| 1 | 6 | 6 |
| -5 | 1 | 6 |
| 4 | 5 | 6 |

Output: `6`

Maximum subarray: `[4, -1, 2, 1]`

### Key Logic

```cpp
currSum = max(nums[i], currSum + nums[i]);
maxSum = max(maxSum, currSum);
```

- `currSum`: Maximum subarray sum ending at the current index.
- `maxSum`: Overall maximum subarray sum found so far.

### Complexity

- Time Complexity: O(n)
- Space Complexity: O(1)

### Important Points

- Subarray must be contiguous.
- Initialise both variables with `nums[0]`, not `0`, to handle all-negative arrays.
- If the current sum becomes negative, starting a new subarray may be better.

### Pattern to Remember

**Current element vs Previous sum + Current element**

Choose the maximum at every step.
