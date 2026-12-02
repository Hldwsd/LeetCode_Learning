---
aliases:
  - LeetCode-377
tags:
  - 动态规划
difficulty: 2
日期: 2026-12-02
---
# 题目
## 描述
[LeetCode-377.组合总和 Ⅳ](https://leetcode.cn/problems/combination-sum-iv/description/)
( ==很像背包 但不是背包==：**背包问题是组合—不考虑顺序**，该题是**排序** )

给你一个由 **不同** 整数组成的数组 `nums` ，和一个目标整数 `target` 。请你从 `nums` 中找出并返回总和为 `target` 的元素组合的个数。

题目数据保证答案符合 32 位整数范围。

## 示例

**示例 1：**
	**输入：** `nums = [1,2,3], target = 4`
	**输出：** `7`
	**解释：**
	`所有可能的组合为：`
	`(1, 1, 1, 1)`
	`(1, 1, 2)`
	`(1, 2, 1)`
	`(1, 3)`
	`(2, 1, 1)`
	`(2, 2)`
	`(3, 1)`
	请注意，==顺序不同==的序列被视作==不同的组合==。

**示例 2：**
	**输入：** `nums = [9], target = 3`
	**输出：** `0`

```Python
class Solution:  
    def combinationSum4(self, nums: list[int], target: int) -> int:
```

# 代码
## 题解
### 朴素递归:

```Python
from functools import cache  
class Solution:  
    def combinationSum4(self, nums: list[int], target: int) -> int:  
        @cache  
        def f(i):    # 总和为i时的 组合方法数  
            if i == 0:  
                return 1  
            res = 0  
            for j in range(len(nums)):  
                if i - nums[j] >= 0:  
                    res += f(i - nums[j])  
            return res  
        return f(target)
```

### dp动态规划:

```Python
class Solution:  
    def combinationSum4(self, nums: list[int], target: int) -> int:  
        dp = [0] * (target + 1)   # dp[i]: 总和为 i 时的组合方法数  
        dp[0] = 1                 # 凑出 0 有一种方法：什么都不选  
        for i in range(1, target + 1):          # 从小到大枚举总和  
            for x in nums:                      # 枚举最后选的那个数  
                if i - x >= 0:  
                    dp[i] += dp[i - x]  
        return dp[target]
```