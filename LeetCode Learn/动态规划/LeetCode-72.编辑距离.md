---
aliases:
  - LeetCode-72
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-30
---
# 题目
## 描述
[LeetCode-72.编辑距离](https://leetcode.cn/problems/edit-distance/)
~~卷狗太多了(hard都变middle)~~

给你两个单词 `word1` 和 `word2`， _请返回将 `word1` 转换成 `word2` 所使用的最少操作数_  。

你可以对一个单词进行如下三种操作：

- 插入一个字符
- 删除一个字符
- 替换一个字符

## 示例

**示例 1：**
	**输入：** `word1 = "horse", word2 = "ros"`
	**输出：** `3`
	**解释：**
	horse -> rorse (将 'h' 替换为 'r')
	rorse -> rose (删除 'r')
	rose -> ros (删除 'e')

**示例 2：**
	**输入：** `word1 = "intention", word2 = "execution"`
	**输出：** `5`
	**解释：**
	intention -> inention (删除 't')
	inention -> enention (将 'i' 替换为 'e')
	enention -> exention (将 'n' 替换为 'x')
	exention -> exection (将 'n' 替换为 'c')
	exection -> execution (插入 'u')

```Python
class Solution:  
    def minDistance(self, word1: str, word2: str) -> int:
```

# 代码
## 题解
### 朴素递归:
范围型定义：
	从后往前进行比较，方便操作(例如：插入是往后插，只需要移动指针不用进行真实操作)
```Python
from functools import cache  
class Solution:  
    def minDistance(self, word1: str, word2: str) -> int:  
        # 从0分别到第i、j位 的最小操作数
		@cache
        def f(i, j):  
            # base case  
            # 当前串 为空, word2[0~j] 还有 j+1 个字符  
            if i == -1:  
                # 全部添加为 word2[0~j] 的操作数  
                return j+1  
            # 目标串 为空, word1[0~i] 还有 i+1 个字符  
            if j == -1:  
                # 要把 word1[0~i] 全部删除 的操作数  
                return i+1  
				
            if word1[i] == word2[j]:  
                # 当前位置相等, 各考虑前一位操作数  
                return f(i-1, j-1)  
				
            # 不相等, 按三种操作讨论不同情况  
            else:  
                # 插入: 往i后插入: i+1与当前j相等, 故考虑前一位: i与j-1  
                insert = f(i, j-1) + 1  
                # 删除: 删除i, 故考虑i-1与j的操作数  
                delete = f(i-1, j) + 1  
                # 替换: 替换后i、j相同, 各看前一位操作数  
                replace = f(i-1, j-1) + 1  
                return min(insert, delete, replace)  
        return f(len(word1)-1,len(word2)-1)
```

**前缀型定义:**
为了不考虑 `-1` 情况，可改写函数：`g(i, j)` word1前i个子串到word2j个子串的最小操作数
	`f(i-1, j-1) = g(i, j)`
	1. 原函数进行变换——把 `i` `j` 替换为 `i-1` `j-1`
	2. 利用`f(i-1, j-1) = g(i, j)` , `f(i-2, j-2) = g(i-1, j-1)` 替换
```Python
from functools import cache  
class Solution:  
    def minDistance(self, word1: str, word2: str) -> int:  
        #  word1前i个子串到word2j个子串的最小操作数  
        @cache  
        def g(i, j):  
            if i == 0:  
                return j  
            if j == 0:  
                return i  
      
            if word1[i - 1] == word2[j - 1]:  
                return g(i - 1, j - 1)  
      
            else:  
                insert = g(i, j - 1) + 1  
                delete = g(i - 1, j) + 1  
                replace = g(i - 1, j - 1) + 1  
                return min(insert, delete, replace)  
      
        return g(len(word1), len(word2))
```

### 递推公式:

```Math
f(i, j) = f(i-1, j-1) if word1[i-1] == word2[j-1] else min( f(i, j-1) + 1, f(i-1, j) + 1, f(i-1, j-1) + 1 )
```

### dp动态规划:

```Python
class Solution:  
    def minDistance(self, word1: str, word2: str) -> int:  
        m = len(word1)  
        n = len(word2)  
        dp = [[0]*(n+1) for _ in range(m+1)]  
        for i in range(m+1):  
            dp[i][0] = i  
        for j in range(n+1):  
            dp[0][j] = j  
        for i in range(1,m+1):  
            for j in range(1,n+1):  
                if word1[i-1] == word2[j-1]:  
                    dp[i][j] = dp[i-1][j-1]  
                else:  
                    insert = dp[i][j-1] + 1  
                    delete = dp[i-1][j] + 1  
                    replace = dp[i-1][j-1] + 1  
                    dp[i][j] = min(insert, delete, replace)  
        return dp[m][n]
```