---
aliases:
  - LeetCode-416
tags:
  - 动态规划
  - 背包问题
difficulty: 2
日期: 2026-12-01
---
# 题目
## 描述
[LeetCode-416.分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/)

给你一个 **只包含正整数** 的 **非空** 数组 `nums` 。请你判断是否可以将这个数组分割成两个子集，使得两个子集的元素和相等。

## 示例

**示例 1：**
	**输入：** `nums = [1,5,11,5]`
	**输出：** `true`
	**解释：** `数组可以分割成 [1, 5, 5] 和 [11] 。`

**示例 2：**
	**输入：** `nums = [1,2,3,5]`
	**输出：** `false`
	**解释：** `数组不能分割成两个元素和相等的子集。`

```Python
class Solution:  
    def canPartition(self, nums: list[int]) -> bool:
```

# 代码
## 题解
### 朴素递归:

```Python
from functools import cache  
class Solution:  
    def canPartition(self, nums: list[int]) -> bool:  
        # 两子集和相等, 拆解成 子集和为总和的一半  
        # 故: 若总和为基数, 则必False  
        sum_num = sum(nums)  
        if sum_num % 2 == 1:  
            return False  
        target = sum_num//2  
        # 选择 前i个数后 剩余和为 rest_num
        @cache  
        def f(i, rest_num):
            if rest_num == 0:
                return True
            if i == 0:
                return False
            # 能选  
            if rest_num >= nums[i-1]:  
                # # 选  
                # a = f(i-1, rest_num - nums[i-1])  
                # # 不选  
                # b = f(i-1, rest_num)  
                # return a or b
                # 剪枝  
                return f(i-1, rest_num - nums[i-1]) or f(i-1, rest_num)  
            # 不能选  
            else:  
                return f(i-1, rest_num)  
        return f(len(nums), target)
```

### dp动态规划:

```Python
class Solution:  
    def canPartition(self, nums: list[int]) -> bool:  
        sum_num = sum(nums)  
        n = len(nums)  
        if sum_num % 2 == 1:  
            return False  
        target = sum_num//2  
        dp = [[False] * (target+1) for _ in range(n+1)]  
        for i in range(n+1):  
            dp[i][0] = True  
        for i in range(1,n+1):  
            for rest_num in range(target+1):  
                # 能选  
                if rest_num >= nums[i-1]:  
                    dp[i][rest_num] = dp[i-1][rest_num - nums[i-1]] or dp[i-1][rest_num]  
                # 不能选  
                else:  
                    dp[i][rest_num] = dp[i-1][rest_num]  
        return dp[n][target]
```