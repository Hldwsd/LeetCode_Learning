---
aliases:
  - LeetCode-1143
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-29
---
# 题目
## 描述
[LeetCode-1143.最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/description/)

给定两个字符串 `text1` 和 `text2`，返回这两个字符串的最长 **公共子序列** 的长度。如果不存在 **公共子序列** ，返回 `0` 。

一个字符串的 **子序列** 是指这样一个新的字符串：它是由原字符串在不改变字符的相对顺序的情况下删除某些字符（也可以不删除任何字符）后组成的新字符串。

- 例如，`"ace"` 是 `"abcde"` 的子序列，但 `"aec"` 不是 `"abcde"` 的子序列。

两个字符串的 **公共子序列** 是这两个字符串所共同拥有的子序列。

## 示例

**示例 1：**
	**输入：** `text1 = "abcde", text2 = "ace"`
	**输出：** `3`
	**解释：** `最长公共子序列是 "ace" ，它的长度为 3 。`

**示例 2：**
	**输入：** `text1 = "abc", text2 = "abc"`
	**输出：** `3`
	**解释：** `最长公共子序列是 "abc" ，它的长度为 3 。`

**示例 3：**
	**输入：** `text1 = "abc", text2 = "def"`
	**输出：** `0`
	**解释：** `两个字符串没有公共子序列，返回 0 。`

```Python
class Solution:  
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
```

# 代码
## 题解
### 朴素递归:

```Python
from functools import cache  
class Solution:  
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:  
        @cache  
        # 0~i 的text1 和 0~j 的text2 中的最长公共子序列 长度  
        def f(i, j):
            if i < 0 or j < 0:  
                return 0  
            # 字符一样  
            if text1[i] == text2[j]:
	            # 取 i、j 前一位 最长公共子序列的长度 + 1
                return f(i-1, j-1) + 1  
            # 不一样  
            else:
	            # 两个 前一位 记录的长度 取最大
                return max(f(i-1, j), f(i, j-1))  
        return f(len(text1)-1, len(text2)-1)
```

### 递推公式:

```Math
f(i, j) = f(i-1, j-1) + 1 if text1[i] == text2[j] else max(f(i-1, j), f(i, j-1))
```

### dp动态规划:

```Python
class Solution:  
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:  
        a = len(text1)  
        b = len(text2)  
        dp = [[0]*(b+1) for _ in range(a+1)]  
        for i in range(a):  
            for j in range(b):  
                dp[i][j] = dp[i-1][j-1] + 1 if text1[i] == text2[j] else max(dp[i-1][j], dp[i][j-1])  
        return dp[a-1][b-1]
```