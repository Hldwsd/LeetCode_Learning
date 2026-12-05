---
aliases: LeetCode-122
tags:
  - 动态规划
  - 状态机DP
  - 贪心算法
difficulty: 2
日期: 2026-12-03
---
# 题目
## 描述
[LeetCode-122.买卖股票的最佳时机II](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/)

给你一个整数数组 `prices` ，其中 `prices[i]` 表示某支股票第 i 天的价格。

在每一天，你可以决定是否购买和/或出售股票。你在任何时候 最多 只能持有 一股 股票。然而，你可以在 同一天 多次买卖该股票，但要确保你持有的股票不超过一股。

返回 你能获得的 最大 利润 。

## 示例

**示例 1：**
	输入： `prices = [7,1,5,3,6,4]`
    输出： `7`
    解释：在第 2 天（股票价格 = 1）的时候买入，在第 3 天（股票价格 = 5）的时候卖出, 这笔交易所能获得利润 = 5 - 1 = 4。
    随后，在第 4 天（股票价格 = 3）的时候买入，在第 5 天（股票价格 = 6）的时候卖出, 这笔交易所能获得利润 = 6 - 3 = 3。
    最大总利润为 4 + 3 = 7 。

**示例 2：**
	输入： `prices = [1,2,3,4,5]`
    输出： `4`
    解释：在第 1 天（股票价格 = 1）的时候买入，在第 5 天 （股票价格 = 5）的时候卖出, 这笔交易所能获得利润 = 5 - 1 = 4。
    最大总利润为 4 。

**示例 3：**
	输入： `prices = [7,6,4,3,1]`
    输出： `0`
    解释：在这种情况下, 交易无法获得正利润，所以不参与交易可以获得最大利润，最大利润为 0。

```Python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
```

# 代码
## 题解一
**动态规划**
### 朴素递归:
**状态机DP:**
	后面情况受当前情况影响 (后续情况受制于前面状态: 是否持有股票) 
    加一个条件表示当前状态: 增加 `f()` 维度: `hoding` 表示是否持有股票

```mermaid
flowchart LR
    A[有股票] -->|卖| B[没股票]
    B[没股票] -->|买| A[有股票]
    A[有股票] -->|保持| A[有股票]
    B[没股票] -->|保持| B[没股票]
```

```Python
from functools import cache
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        # 在0~i 天 股票状态为 hoding 时的最大利益
        @cache
        def f(i, hoding):   # hoding: 0 | 1
            if i == 0:
                return -prices[0] if hoding else 0
            # 第i天结束时 是否持有股票
            # 有
            if hoding:
                a = f(i-1, 0) - prices[i-1]   # 买
                c = f(i-1, 1)                 # 保持
                return(max(a, c))
            # 无
            else:
                b = f(i-1, 1) + prices[i-1]   # 卖
                c = f(i-1, 0)                 # 保持
                return max(b, c)
        return f(len(prices), 0)
```

### dp动态规划:

```Python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        # 在0~i 天 股票状态为 hoding 时的最大利益
        dp = [[0]*2 for _ in range(n+1)]
        dp[0][1] = -prices[0]
        for i in range(1,n+1):
            # 有
            a = dp[i-1][0] - prices[i-1]   # 买
            c = dp[i-1][1]                 # 保持
            dp[i][1] = max(a, c)
            # 无
            b = dp[i-1][1] + prices[i-1]   # 卖
            c = dp[i-1][0]                 # 保持
            dp[i][0] =  max(b, c)
        return dp[len(prices)][0]
```

### 滚动数组:

```Python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        # 在0~i 天 股票状态为 hoding 时的最大利益
        dp = [0]*2
        dp[1] = -prices[0]
        for i in range(1,n+1):
            pre_dp = dp
            # 有
            a = pre_dp[0] - prices[i-1]   # 买
            c = pre_dp[1]                 # 保持
            dp[1] = max(a, c)
            # 无
            b = pre_dp[1] + prices[i-1]   # 卖
            c = pre_dp[0]                 # 保持
            dp[0] =  max(b, c)
        return dp[0]
```

## 题解二
**贪心算法**
	每步只选择当前最优的情况：**低买高卖**

```mermaid
xychart
    title "每日股票价格"
    x-axis "天数" [1, 2, 3, 4, 5, 6]
    y-axis "价格" 0 --> 10
    line [7, 1, 5, 3, 6, 4]
```

只考虑近两天的股票价格，若涨则买，若跌则卖
	与 “只考虑 最高点、最低点买卖“ 相同——只要把握上涨的机会就是全局最优，若连续上涨可把中间的买卖当成中间值
```Python
class Solution:  
    def maxProfit(self, prices: list[int]) -> int:  
        # 今天与昨天比较 i为今天 i-1为昨天  
        res = 0  
        for i in range(1,len(prices)):  # 今天从1开始 昨天为0  
            if prices[i] > prices[i-1]:  
                res += prices[i]-prices[i-1]  
        return res
```