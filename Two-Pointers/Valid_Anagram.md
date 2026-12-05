
# Valid Anagram – LeetCode 242

## Approach: Two HashMaps

1. Create two unordered_maps to store character frequencies.
2. Traverse string `s` and count each character in `mp1`.
3. Traverse string `t` and count each character in `mp2`.
4. Compare both maps. If equal, return true; otherwise false.

## Code

```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
        if(s.length() != t.length()) return false;

        unordered_map<char, int> mp1, mp2;

        for(int i = 0; i < s.length(); i++) {
            mp1[s[i]]++;
        }

        for(int i = 0; i < t.length(); i++) {
            mp2[t[i]]++;
        }

        return mp1 == mp2;
    }
};
```

## Complexity
- Time: O(n)
- Space: O(n)
