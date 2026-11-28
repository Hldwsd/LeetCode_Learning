---
aliases:
  - LeetCode-53
tags:
  - 动态规划
  - 结尾型定义
difficulty: 2
日期: 2026-11-28
---
# 题目
## 描述
[LeetCode-53.最大子数组和](https://leetcode.cn/problems/maximum-subarray/)

给你一个整数数组 `nums` ，请你找出一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

**子数组**是数组中的一个连续部分。
~~前缀和太慢了~~

## 示例

**示例 1：**
	**输入：** `nums = [-2,1,-3,4,-1,2,1,-5,4]`
	**输出：** `6`
	**解释：** `连续子数组 [4,-1,2,1] 的和最大，为 6 。`

**示例 2：**
	**输入：** `nums = [1]`
	**输出：** `1`

**示例 3：**
	**输入：** `nums = [5,4,-1,7,8]`
	**输出：** `23`

```Python
class Solution:  
    def maxSubArray(self, nums: list[int]) -> int:
```

# 代码
## 题解
### 朴素递归:
**状态定义**：
> 1. 范围型定义：普通状态定义 (`f(i)` 0~i 范围 连续子数组的最大和 )无法满足本题的条件时，考虑 ==增加限制条件==
> 无法判断 `f(i)` 内哪个子数组最大，并且不能轻易加上 i ，可能是不连续
>
> 2. **结尾型定义**：0~1范围 ==以i为结尾的== 连续子数组的最大和
> 定死 i-1 到 i 可以是连续的子数组，只需要考虑：当前 i 是否加上 `f(i-1)` 组成新最大数组

```Python
from functools import cache  
class Solution:  
    def maxSubArray(self, nums: list[int]) -> int:  
        @cache
        # 0~1范围 以i为结尾的 连续子数组的最大和
        def f(i):
	        # base case  
            if i == 0:  
                return nums[0]
            # 大于0：有帮助
            if f(i-1)>0:  
                cur = f(i-1) + nums[i]
            # 没帮助
            else:  
                cur = nums[i]  
            return cur
        # 从 以0~n-1为后缀 中找一个最大的返回
        return max(f(n) for n in range(len(nums)))
```

### 递推公式:

```Math
f(i) = f(i-1) + nums[i] if f(i-1)>0 else nums[i]
```

### dp动态规划:

```Python
class Solution:  
    def maxSubArray(self, nums: list[int]) -> int:  
        n = len(nums)  
        dp = [0]*n  
        for i in range(n):  
            dp[i] = dp[i-1] + nums[i] if dp[i-1]>0 else nums[i]  
        return max(dp)
```