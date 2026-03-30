# 🔁 Palindrome Partitioning (LeetCode 131)

## 📌 Problem Statement

Given a string `s`, partition it such that **every substring** of the partition is a **palindrome**.

Return **all possible palindrome partitioning** of `s`.

---

## 🧠 Approach (Backtracking)

We use **backtracking** to explore all possible partitions:

* Start from index `0`
* Try every possible substring
* If substring is a **palindrome**:

  * Add it to the current path
  * Recur for the remaining string
  * Backtrack (remove last added substring)

---

## ⚙️ Algorithm

1. Loop from `start` to end of string
2. Check if substring is palindrome
3. If yes:

   * Add substring to path
   * Recurse for next index
   * Remove substring (backtrack)

---

## 💻 Code (C++)

```cpp
class Solution {
public:
    vector<vector<string>> result;

    bool isPalindrome(string &s, int start, int end) {
        while (start <= end) {
            if (s[start++] != s[end--]) return false;
        }
        return true;
    }

    void backtrack(string &s, int start, vector<string> &path) {
        if (start == s.size()) {
            result.push_back(path);
            return;
        }

        for (int i = start; i < s.size(); i++) {
            if (isPalindrome(s, start, i)) {
                path.push_back(s.substr(start, i - start + 1));
                backtrack(s, i + 1, path);
                path.pop_back();
            }
        }
    }

    vector<vector<string>> partition(string s) {
        vector<string> path;
        backtrack(s, 0, path);
        return result;
    }
};
```

---

## 📊 Example

### Input:

```
s = "aab"
```

### Output:

```
[
  ["a","a","b"],
  ["aa","b"]
]
```

---

## ⏱ Complexity Analysis

* **Time Complexity:** `O(2^n * n)`
* **Space Complexity:** `O(n)` (excluding result)

---

## 🏷 Tags

* Backtracking
* Recursion
* String

---

## ⭐ Key Insight

At every index, we try **all possible palindrome cuts**, and backtrack to explore all valid partitions.

---

## 📂 Repository Name Suggestion

```
palindrome-partitioning-backtracking
```

---

## 🙌 Contribute

Feel free to fork this repo and add:

* Optimized DP solution
* Other language implementations
* Visual explanations
