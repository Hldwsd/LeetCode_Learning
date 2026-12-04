---
aliases:
  - LeetCode-516
tags:
  - 动态规划
difficulty: 2
日期: 2026-12-04
---
# 题目
## 描述
[LeetCode-516.最长回文子序列](https://leetcode.cn/problems/longest-palindromic-subsequence/)

给你一个字符串 `s` ，找出其中最长的回文子序列，并返回该序列的长度。

子序列定义为：不改变剩余字符顺序的情况下，删除某些字符或者不删除任何字符形成的一个序列。

## 示例

**示例 1：**
	**输入：** `s = "bbbab"`
	**输出：** `4`
	**解释：** `一个可能的最长回文子序列为 "bbbb" 。`

**示例 2：**
	**输入：** `s = "cbbd"`
	**输出：** `2`
	**解释：** `一个可能的最长回文子序列为 "bb" 。`

```Python
class Solution:  
    def longestPalindromeSubseq(self, s: str) -> int:
```

# 代码
## 题解
### 朴素递归:
区间dp

```Python
from functools import cache  
class Solution:  
    def longestPalindromeSubseq(self, s: str) -> int:  
        @cache  
        def f(i, j):    # 区间dp: i~j 内的子串是否为回文  
            # base case  
            if i == j:  
                return 1  
            if i > j:  
                return 0  
            # 第i位和第j位相等  
            if s[i] == s[j]:  
                return f(i+1, j-1) + 2  
            else:  
                return max(f(i, j-1), f(i+1, j))  
        return f(0,len(s)-1)
```

### dp动态规划:
	dp数组示例：长宽为 `n - 1`
	1  g  h  i   j
	0  1  d  e  f
	0  0  1  b  c
	0  0  0  1  a     n-2=3
	0  0  0  0  1     n-1=4
               n-1
填写顺序从右下角开始，从左往右，填满一层到上一层最左端
a -> b -> c -> ··· -> j

```Python
class Solution:  
    def longestPalindromeSubseq(self, s: str) -> int:  
        n = len(s)  
        dp = [[0]*n for _ in range(n)]  
        for i in range(n):  
            dp[i][i] = 1  
        for i in range(n-2,-1,-1):  
            for j in range(i+1,n):  
                if s[i] == s[j]:  
                    dp[i][j] = dp[i+1][j-1] + 2  
                else:  
                    dp[i][j] = max(dp[i][j-1], dp[i+1][j])  
        return dp[0][n-1]
```

### 滚动数组:

```Python
class Solution:  
    def longestPalindromeSubseq(self, s: str) -> int:  
        n = len(s)  
        dp = [0]*n  
        for i in range(n-1,-1,-1):  
            pre_dp = 0  
            dp[i] = 1  
            for j in range(i+1,n):  
                tmp = dp[j]  
                if s[i] == s[j]:  
                    dp[j] = pre_dp + 2  
                else:  
                    dp[j] = max(dp[j], dp[j-1])  
                pre_dp = tmp  
        return dp[n-1]
```