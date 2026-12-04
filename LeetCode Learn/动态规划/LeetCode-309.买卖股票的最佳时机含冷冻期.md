---
aliases:
  - LeetCode-309
tags:
  - 动态规划
  - 状态机DP
difficulty: 2
日期: 2026-12-04
---
# 题目
## 描述
[LeetCode-309.买卖股票的最佳时机含冷冻期](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-with-cooldown/)

给定一个整数数组`prices`，其中第  `prices[i]` 表示第 `i` 天的股票价格 。​

设计一个算法计算出最大利润。在满足以下约束条件下，你可以尽可能地完成更多的交易（多次买卖一支股票）:

- 卖出股票后，你无法在第二天买入股票 (即冷冻期为 1 天)。

**注意：**你不能同时参与多笔交易（你必须在再次购买前出售掉之前的股票）。

## 示例

**示例 1：**
	**输入:**  `prices = [1,2,3,0,2]`
	**输出:**  `3 ``
	**解释:**  `对应的交易状态为: [买入, 卖出, 冷冻期, 买入, 卖出]`

**示例 2：**
	**输入:**  `prices = [1]`
	**输出:**  `0`

```Python
class Solution:  
    def maxProfit(self, prices: list[int]) -> int:
```

# 代码
## 题解
### 朴素递归:
**状态机DP:**
	加一个条件表示当前状态

```mermaid
flowchart LR
    A[有股票] -->|卖| C[冷冻期]
    C[冷冻期] -->|休息| B[没股票]
    B[没股票] -->|买| A[有股票]
    
    A[有股票] -->|休息| A[有股票]
    B[没股票] -->|休息| B[没股票]
```

```Python
from functools import cache  
class Solution:  
    def maxProfit(self, prices: list[int]) -> int:  
        n = len(prices)  
        # 前0~i天 结束状态为state 时的最大利润  
        @cache  
        def f(i, state):    # state: 0:没股票 1:有股票 2:冷冻期  
            # base case  
            if i == 0:  
                if state == 0:      # 不买股票  
                    return 0  
                elif state == 1:    # 买股票  
                    return -prices[0]  
                else:               # 第0天不存在冷冻期,故设置不可达值,防止干扰max()  
                    return float("-inf")  
  
            # 当天结束为0  
            if state == 0:  
                return max(f(i- 1, 0), f(i - 1, 2)) # 不买股票 或 冷冻期  
            # 当天结束为1  
            if state == 1:  
                return max(f(i - 1, 1), f(i - 1, 0) - prices[i]) # 不卖股票 或 买股票  
            # 当天结束为2
            else:  
                return f(i-1, 1) + prices[i]  
        return max(f(n-1, 0), f(n-1, 2))    # 要最大收益, 不存在 有股票不卖情况
```

### dp动态规划:

```Python
class Solution:  
    def maxProfit(self, prices: list[int]) -> int:  
        n = len(prices)  
        # 前0~i天 结束状态为state 时的最大利润  
        dp = [[0]*3 for _ in range(n)]  
        dp[0][1] = -prices[0]  
        dp[0][2] = float("-inf")  
        for i in range(1,n):  
            # 当天结束为0  
            dp[i][0] = max(dp[i- 1][0], dp[i - 1][2]) # 不买股票 或 冷冻期  
            # 当天结束为1  
            dp[i][1] = max(dp[i - 1][1], dp[i - 1][0] - prices[i]) # 不卖股票或买股票
            # 当天结束为2  
            dp[i][2] = dp[i-1][1] + prices[i]  
        return max(dp[n-1][0], dp[n-1][2])    # 要最大收益, 不存在 有股票不卖情况
```

### 滚动数组:
~~其实是变量(doge)~~

```Python
class Solution:  
    def maxProfit(self, prices: list[int]) -> int:  
        n = len(prices)  
        # 前0~i天 结束状态为state 时的最大利润  
        a = 0  
        b = -prices[0]  
        c = float("-inf")  
        for i in range(1,n):  
            a, b, c = max(a, c), max(b, a - prices[i]), b + prices[i]  
        return max(a, c)
```