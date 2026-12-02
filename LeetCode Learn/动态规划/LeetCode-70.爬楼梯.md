---
aliases:
  - LeetCode-70
tags:
  - 动态规划
  - 数学
  - 记忆化搜索
difficulty: 1
日期: 2026-11-26
---
# 题目
## 描述
[LeetCode-70.爬楼梯](https://leetcode.cn/problems/climbing-stairs/)

假设你正在爬楼梯。需要 `n` 阶你才能到达楼顶。

每次你可以爬 `1` 或 `2` 个台阶。你有多少种不同的方法可以爬到楼顶呢？

## 示例

**示例 1：**
	**输入：** `n = 2`
	**输出：** `2`
	**解释：** `有两种方法可以爬到楼顶。`
	`1. 1 阶 + 1 阶`
	`2. 2 阶`

**示例 2：**
	**输入：** `n = 3`
	**输出：** `3`
	**解释：** `有三种方法可以爬到楼顶。`
	`1. 1 阶 + 1 阶 + 1 阶`
	`2. 1 阶 + 2 阶`
	`3. 2 阶 + 1 阶`

```Python
class Solution:  
    def climbStairs(self, n: int) -> int:
```

# 代码
## 题解
### 朴素递归:
记忆化搜索
	使用Python库: 缓存装饰器
```Python
from functools import cache
class Solution:  
    def climbStairs(self, n: int) -> int:  
        @cache  
        def f(x):  
            if x == 0 or x == 1:  
                return 1  
            return f(x-1) + f(x-2)  
        return f(n)
```

### dp动态规划:
	目标型定义：
	状态转移方程 (递推公式)：f(x) = f(x-1) + f(x-2)
```Python  
class Solution:  
    def climbStairs(self, n: int) -> int:  
        dp = [0] * (n + 1)  
        dp[0] = 1  
        dp[1] = 1  
        for i in range(2, n + 1):  
            dp[i] = dp[i - 1] + dp[i - 2]  
        return dp[-1]
```

### 滚动数组:
	使用3个变量
```Python
class Solution:  
    def climbStairs(self, n: int) -> int:  
        a = 1  
        b = 1  
        for i in range(n-1):  
            c = a + b  
            a, b = b, c  
        return 1 if n==1 else c
```