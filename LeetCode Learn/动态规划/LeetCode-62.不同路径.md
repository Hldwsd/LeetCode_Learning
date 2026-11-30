---
aliases:
  - LeetCode-62
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-29
---
# 题目
## 描述
[LeetCode-62.不同路径](https://leetcode.cn/problems/unique-paths/)

一个机器人位于一个 `m x n` 网格的左上角 （起始点在下图中标记为 “Start” ）。

机器人每次只能向下或者向右移动一步。机器人试图达到网格的右下角（在下图中标记为 “Finish” ）。

问总共有多少条不同的路径？

## 示例

**示例 1：**
	![](https://pic.leetcode.cn/1697422740-adxmsI-image.png)
	**输入：** `m = 3, n = 7`
	**输出：** `28`

**示例 2：**
	**输入：** `m = 3, n = 2`
	**输出：** `3`
	**解释：**
	从左上角开始，总共有 3 条路径可以到达右下角。
	1. 向右 -> 向下 -> 向下
	2. 向下 -> 向下 -> 向右
	3. 向下 -> 向右 -> 向下

**示例 3：**
	**输入：** `m = 7, n = 3`
	**输出：** `28`

```Python
class Solution:  
    def uniquePaths(self, m: int, n: int) -> int:
```

# 代码
## 题解一：
### 朴素递归:
```Python
from functools import cache  
class Solution:  
    @cache  
    def uniquePaths(self, m: int, n: int) -> int:  
        def f(i, j):  
            if i == 0 and j == 0:  
                return 1  
            if i < 0 or j < 0:  
                return 0  
            return f(i - 1, j) + f(i, j - 1)  
        return f(m - 1, n - 1)
```


### 递推公式:

```Math
f(i) = f(i - 1, j) + f(i, j - 1) 
```

### dp动态规划:

```Python
class Solution:  
    def uniquePaths(self, m: int, n: int) -> int:  
        dp = [[0]*(n+1) for _ in range(m+1)]  
        for row in range(m):  
            for column in range(n):  
                if row == 0 and column == 0:  
                    dp[0][0] = 1  
                else:  
                    dp[row][column] = dp[row - 1][column] + dp[row][column - 1] 
        return dp[m-1][n-1]
```

### 优化：滚动数组
使用一行数组：
```Python
class Solution:  
    def uniquePaths(self, m: int, n: int) -> int:  
        dp = [0]*(n+1)  
        for _ in range(m):  
            for column in range(n):  
                if column == 0:  
                    dp[0] = 1  
                else:  
                    dp[column] += dp[column - 1]  
        return dp[n-1]
```

## 题解二：
彩蛋解法：
	套数学组合公式
$$
C(n,k) = \frac{n!}{k!(n−k)!} 
$$
```Python
from math import comb  
class Solution:  
    def uniquePaths(self, m: int, n: int) -> int:  
        return comb(m + n - 2, m - 1)
```