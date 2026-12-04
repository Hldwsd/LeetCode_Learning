---
aliases:
  - LeetCode-746
tags:
  - 动态规划
difficulty: 1
日期: 2026-11-27
---
# 题目
## 描述
[LeetCode-746.使用最小花费爬楼梯](https://leetcode.cn/problems/min-cost-climbing-stairs/description/)

给你一个整数数组 `cost` ，其中 `cost[i]` 是从楼梯第 `i` 个台阶向上爬需要支付的费用。

一旦你支付此费用，即可选择向上爬 **一个** 或者 **两个** 台阶。

你可以选择从下标为 `0` 或下标为 `1` 的台阶开始爬楼梯。

请你计算并返回达到楼梯顶部的 **最低** 花费，即最后一步之后的那个位置（下标 `cost.length`）。

## 示例

**示例 1：**
	**输入：** `cost = [10,15,20]`
	**输出：** `15`
	**解释：** `你将从下标为 1 的台阶开始。`
	- 支付 15 ，向上爬两个台阶，到达楼梯顶部。
	总花费为 15

**示例 2：**
	**输入：** `cost = [1,100,1,1,1,100,1,1,100,1]`
	**输出：** `6`
	**解释：** `你将从下标为 0 的台阶开始。`
	- 支付 1 ，向上爬两个台阶，到达下标为 2 的台阶。
	- 支付 1 ，向上爬两个台阶，到达下标为 4 的台阶。
	- 支付 1 ，向上爬两个台阶，到达下标为 6 的台阶。
	- 支付 1 ，向上爬一个台阶，到达下标为 7 的台阶。
	- 支付 1 ，向上爬两个台阶，到达下标为 9 的台阶。
	- 支付 1 ，向上爬一个台阶，到达楼梯顶部。
	总花费为 6 。

```Python
class Solution:  
    def minCostClimbingStairs(self, cost: list[int]) -> int:
```

# 代码
## 题解
### 朴素递归:
```Python
from functools import cache  
class Solution:  
    def minCostClimbingStairs(self, cost: list[int]) -> int:  
        @cache  
        def f(x):  
            if x == 0:  
                return 0  
            if x == 1:  
                return 0  
            # 1  
            one = f(x-1) + cost[x-1]  
            # 2  
            two = f(x-2) + cost[x - 2]  
            return min(one, two)  
        return f(len(cost))
```

### 递推公式:
```Math
f(x) = min( f(x-1) + cost[x-1], f(x-2) + cost[x - 2] )
```

### dp动态规划:
```Python
class Solution:  
    def minCostClimbingStairs(self, cost: list[int]) -> int:  
        n = len(cost)  
        dp = [0]*(n+1)  
        for i in range(2,n+1):  
            dp[i] = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2])  
        return dp[-1]
```