```markdown
# Two Sum

## Problem

Given an integer array `nums` and an integer `target`, return the indices of two different elements whose sum equals `target`.

Assumptions:

- Exactly one valid answer exists.
- The same element cannot be used twice.
- Return indices in increasing order.

### Example

```text
nums = [3, 4, 5, 6]
target = 7

Answer = [0, 1]
```

Because:

```text
nums[0] + nums[1] = 3 + 4 = 7
```

---

## Key Idea

For every number `nums[i]`, calculate the number required to reach the target:

```cpp
required = target - nums[i]
```

If `required` has already appeared earlier in the array, then we have found the answer.

A hash map stores:

```text
number -> index where it appeared
```

### Example

```text
nums = [3, 4, 5, 6]
target = 7
```

Iteration:

| Index | Current value | Required value | Hash map before checking | Action |
|------:|--------------:|---------------:|--------------------------|--------|
| 0 | 3 | 4 | `{}` | Store `3 -> 0` |
| 1 | 4 | 3 | `{3 -> 0}` | Found `3`, return `[0, 1]` |

---

## C++ Solution

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;

        for (int i = 0; i < nums.size(); i++) {
            int required = target - nums[i];

            // Check whether the required value appeared earlier.
            if (mp.find(required) != mp.end()) {
                return {mp[required], i};
            }

            // Store the current value and its index.
            mp[nums[i]] = i;
        }

        return {};
    }
};
```

---

## Why Check Before Inserting?

We must ensure that we do not use the same array element twice.

For example:

```text
nums = [5]
target = 10
```

If we inserted `5` before checking, the element could incorrectly match with itself.

Checking first guarantees that the matching value comes from an earlier index.

For:

```text
nums = [5, 5]
target = 10
```

- At index `0`, required value is `5`; it is not in the map, so store `5 -> 0`.
- At index `1`, required value is `5`; it is found in the map.
- Return `[0, 1]`.

---

## Correctness Explanation

At index `i`, let:

```cpp
required = target - nums[i]
```

If `required` was previously stored at index `j`, then:

```text
nums[j] = required
nums[j] + nums[i] = target
```

Therefore, `{j, i}` is a valid answer.

Since values are stored only after being checked, `j < i`, so:

- The indices are different.
- The returned indices are already in increasing order.

Because the problem guarantees exactly one valid pair, returning the first pair found is correct.

---

## Complexity

Let `n` be the number of elements in `nums`.

### Time Complexity

```text
O(n)
```

Each element is processed once, and hash map operations take average `O(1)` time.

### Space Complexity

```text
O(n)
```

In the worst case, the hash map stores almost every element.

---

## Common Mistakes

### 1. Using the same element twice

Incorrect approach:

```cpp
mp[nums[i]] = i;

if (mp.find(target - nums[i]) != mp.end()) {
    // Could match nums[i] with itself
}
```

Check for the required value before inserting the current value.

---

### 2. Returning values instead of indices

The problem asks for:

```text
indices
```

Not:

```text
the two numbers
```

For example, return:

```cpp
{0, 2}
```

not:

```cpp
{4, 6}
```

---

### 3. Forgetting duplicate values

A valid pair can contain equal values:

```text
nums = [5, 5]
target = 10
```

The hash map solution handles this correctly because the first `5` is stored before processing the second `5`.

---

### 4. Returning indices in the wrong order

Since the map only contains earlier indices and `i` is the current index:

```cpp
return {mp[required], i};
```

automatically returns the smaller index first.

---

## Alternative Brute Force Approach

Try every pair of indices:

```cpp
for (int i = 0; i < nums.size(); i++) {
    for (int j = i + 1; j < nums.size(); j++) {
        if (nums[i] + nums[j] == target) {
            return {i, j};
        }
    }
}
```

Complexity:

```text
Time:  O(n^2)
Space: O(1)
```

The hash map solution improves the time complexity to `O(n)` by trading extra space for faster lookups.

---

## Pattern to Remember

This is a common **complement lookup** pattern:

```cpp
needed = target - current
```

Then:

1. Check whether `needed` already exists.
2. If it exists, return the stored index and current index.
3. Otherwise, store the current value and index.

This pattern is useful for many problems involving pairs and target sums.
```
