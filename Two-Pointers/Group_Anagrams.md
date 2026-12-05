
# Group Anagrams – LeetCode 49

## Approach: Sorting + HashMap

1. Create an unordered_map to store sorted strings and their group index.
2. Create a 2D vector `ans` to store anagram groups.
3. Traverse every string in the array.
4. Sort the current string. Anagrams will have the same sorted string.
5. If the sorted string is not present in the map:
   - Store its group index using `ans.size()`.
   - Create a new empty group using `ans.push_back({})`.
6. Push the original string into its corresponding group using the stored index.
7. Return `ans`.

## Code

```cpp
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        vector<vector<string>> ans;
        unordered_map<string,int> mp;

        for(int i = 0; i < strs.size(); i++) {
            string s = strs[i];
            sort(s.begin(), s.end());

            if(mp.find(s) == mp.end()) {
                mp[s] = ans.size();
                ans.push_back({});
            }

            ans[mp[s]].push_back(strs[i]);
        }

        return ans;
    }
};
```

## Example

Input:
`["eat", "tea", "tan", "ate", "nat", "bat"]`

Output:
`[["eat","tea","ate"],["tan","nat"],["bat"]]`

## Important Concepts

- Sorting helps identify anagrams because their sorted strings are identical.
- `mp[s] = ans.size()` stores the index of a new group.
- `ans.push_back({})` creates a new empty group.
- `ans[mp[s]].push_back(strs[i])` adds the original string to its corresponding group.

## Complexity

- Time: O(n × k log k)
- Space: O(n × k)

Where `n` = number of strings and `k` = maximum length of a string.
