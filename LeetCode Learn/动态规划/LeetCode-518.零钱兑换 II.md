---
aliases:
  - LeetCode-518
tags:
  - 动态规划
  - 背包问题
difficulty: 2
日期: 2026-12-02
---
# 题目
## 描述
[LeetCode-518.零钱兑换 II](https://leetcode.cn/problems/coin-change-ii/)

给你一个整数数组 `coins` 表示不同面额的硬币，另给一个整数 `amount` 表示总金额。

请你计算并返回可以凑成总金额的硬币组合数。如果任何硬币组合都无法凑出总金额，返回 `0` 。

假设每一种面额的硬币有无限个。 

题目数据 **保证** **最终** 结果符合 **32 位** 带符号整数。

## 示例

**示例 1：**
	**输入：** `amount = 5, coins = [1, 2, 5]`
	**输出：** `4`
	**解释：** `有四种方式可以凑成总金额：`
	`5=5`
	`5=2+2+1`
	`5=2+1+1+1`
	`5=1+1+1+1+1`

**示例 2：**
	**输入：** `amount = 3, coins = [2]`
	**输出：** `0`
	**解释：** `只用面额 2 的硬币不能凑成总金额 3 。`

**示例 3：**
	**输入：** `amount = 10, coins = [10]`
	**输出：** `1`

```Python
class Solution:  
    def change(self, amount: int, coins: list[int]) -> int:
```

# 代码
## 题解

### 朴素递归:

```Python
from functools import cache  
class Solution:  
    def change(self, amount: int, coins: list[int]) -> int:  
        # 从前i个硬币中选 金额还差rest时 的组合方式  
        @cache  
        def f(i, rest):  
            if rest == 0:  
                return 1  
            if i == 0:  
                return 0  
            # 可以选  
            if rest >= coins[i-1]:  
                # 选  
                a = f(i, rest - coins[i-1])  
                # 不选  
                b = f(i-1, rest)  
                return a+b  
            return f(i-1, rest)  
        return f(len(coins), amount)
```


### dp动态规划:

```Python
class Solution:  
    def change(self, amount: int, coins: list[int]) -> int:  
        n = len(coins)  
        # 从前i个硬币中选 金额还差rest时 的组合方式  
        dp = [[0]*(amount+1) for _ in range(n+1)]  
        for i in range(n+1):  
            dp[i][0] = 1  
        for i in range(1, n+1):  
            for rest in range(1, amount+1):  
                if rest >= coins[i-1]:  
                    dp[i][rest] = dp[i][rest - coins[i-1]] + dp[i-1][rest]  
                else:  
                    dp[i][rest] = dp[i-1][rest]  
        return dp[len(coins)][amount]
```

### 滚动数组:

```Python
class Solution:  
    def change(self, amount: int, coins: list[int]) -> int:  
        n = len(coins)  
        dp = [0]*(amount+1)  
        dp[0] = 1  
        for i in range(1, n+1):  
            pre_dp = dp  
            for rest in range(1, amount+1):  
                if rest >= coins[i-1]:  
                    dp[rest] = pre_dp[rest - coins[i-1]] + pre_dp[rest]  
                else:  
                    dp[rest] = pre_dp[rest]  
        return dp[amount]
```