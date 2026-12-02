---
aliases:
  - LeetCode-322
tags:
  - 动态规划
  - 背包问题
difficulty: 2
日期: 2026-12-02
---
# 题目
## 描述
[LeetCode-322.零钱兑换](https://leetcode.cn/problems/coin-change/description/)

给你一个整数数组 `coins` ，表示不同面额的硬币；以及一个整数 `amount`，表示总金额。

计算并返回可以凑成总金额所需的 **最少** 的硬币个数。如果没有任何一种硬币组合能组成总金额，返回 -1 。

你可以认为每种硬币的数量是无限的。

## 示例

**示例 1：**
	**输入：** `coins = [1, 2, 5], amount = 11`
	**输出：** `3` 
	**解释：** `11 = 5 + 5 + 1`

**示例 2：**
	**输入：** `coins = [2], amount = 3`
	**输出：** `-1`

**示例 3：**
	**输入：** `coins = [1], amount = 0`
	**输出：** `0`

```Python
class Solution:  
    def coinChange(self, coins: list[int], amount: int) -> int:
```

# 代码
## 题解
### 朴素递归:

```Python
from cmath import inf  
from functools import cache  
  
class Solution:  
    def coinChange(self, coins: list[int], amount: int) -> int:  
        # 在前i个硬币中取, 金额还差rest时, 硬币的个数  
        @cache  
        def f(i, rest):  
            if rest == 0:  # rest优先级高, 先填
                return 0
            if i == 0:  # inf优先级低, 后填
                # 本来返回-1, 但后续需要进行min比较, -1会干扰结果  
                # return -1  
                return inf  # 返回一个不可达数据  
            # 容量够  
            if rest >= coins[i-1]:  
                # 选, 可继续选  
                a = f(i, rest - coins[i-1]) + 1  
                # 不选  
                b = f(i-1, rest)  
                return min(a, b)  
            return f(i-1, rest)  
        res = f(len(coins), amount)  
        return -1 if res == inf else res
```

### dp动态规划:

```Python
from cmath import inf  
  
class Solution:  
    def coinChange(self, coins: list[int], amount: int) -> int:  
        n = len(coins)  
        # 在前i个硬币中取, 金额还差rest时, 硬币的个数  
        dp = [[inf]*(amount+1) for _ in range(n+1)]   # inf优先级低, 先填  
        # rest优先级高, 后填  
        for i in range(n+1):  
            dp[i][0] = 0  
        for i in range(1,n+1):  
            for rest in range(1,amount+1):  
                if rest >= coins[i-1]:  
                    a = dp[i][rest - coins[i-1]] + 1  
                    b = dp[i-1][rest]  
                    dp[i][rest] = min(a, b)  
                else:  
                    dp[i][rest] = dp[i-1][rest]  
        return -1 if dp[n][amount] == inf else dp[n][amount]
```

### 滚动数组:

```Python
from cmath import inf  
  
class Solution:  
    def coinChange(self, coins: list[int], amount: int) -> int:  
        n = len(coins)  
        # 在前i个硬币中取, 金额还差rest时, 硬币的个数  
        dp = [inf]*(amount+1)
        dp[0] = 0  
        for i in range(n):  
            pre_dp = dp  
            for rest in range(1,amount+1):  
                if rest >= coins[i-1]:  
                    a = pre_dp[rest - coins[i-1]] + 1  
                    b = pre_dp[rest]  
                    dp[rest] = min(a, b)  
                else:  
                    dp[rest] = pre_dp[rest]  
        return -1 if dp[amount] == inf else dp[amount]
```