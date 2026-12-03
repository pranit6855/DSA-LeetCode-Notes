# 11. Container With Most Water (LeetCode 11)

## Problem
Given an array `height[]`, find two lines that can hold the maximum amount of water.

**Example:**
```cpp
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
```

## Approach: Two Pointers

- Take two pointers: `left = 0` and `right = n-1`.
- Calculate area using both heights.
- Update maximum area.
- Move the pointer having the smaller height.
- Repeat until both pointers meet.

### Formula

```cpp
area = min(height[left], height[right]) * (right - left);
```

### Why move the smaller height?

- Water is limited by the smaller height.
- Width decreases whenever we move a pointer.
- Moving the taller pointer cannot increase the limiting height.
- Moving the smaller pointer gives a chance to find a taller boundary.

## Code (C++)

```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int left = 0;
        int right = height.size() - 1;

        int ans = 0;

        while (left < right) {
            int h = min(height[left], height[right]);
            int w = right - left;

            int area = h * w;

            ans = max(ans, area);

            if (height[left] < height[right]) {
                left++;
            }
            else {
                right--;
            }
        }

        return ans;
    }
};
```

## Complexity

- **Time:** O(n) — Each pointer moves at most n times.
- **Space:** O(1) — Only a few variables are used.

## Key Takeaway

**Two Pointers + Greedy**

Always move the pointer with the smaller height because it limits the water capacity.
