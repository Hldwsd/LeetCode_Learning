---
aliases:
  - LeetCode-300
tags:
  - 动态规划
  - 结尾型定义
difficulty: 2
日期: 2026-11-28
---
# 题目
## 描述
[LeetCode-300.最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/description/)

给你一个整数数组 `nums` ，找到其中最长严格递增子序列的长度。

**子序列** 是由数组派生而来的序列，删除（或不删除）数组中的元素而不改变其余元素的顺序。例如，`[3,6,2,7]` 是数组 `[0,3,1,6,2,2,7]` 的子序列。

## 示例

**示例 1：**
	**输入：** `nums = [10,9,2,5,3,7,101,18]`
	**输出：** `4`
	**解释：** `最长递增子序列是 [2,3,7,101]，因此长度为 4 。`

**示例 2：**
	**输入：** `nums = [0,1,0,3,2,3]`
	**输出：** `4`

**示例 3：**
	**输入：** `nums = [7,7,7,7,7,7,7]`
	**输出：** `1`

```Python
class Solution:  
    def lengthOfLIS(self, nums: list[int]) -> int:
```

# 代码
## 题解
### 朴素递归:
**结尾型定义**
```Python
from functools import cache  
class Solution:  
    def lengthOfLIS(self, nums: list[int]) -> int:  
        @cache
        # 以序列i为末尾 最长递增子序列的长度
        def f(i):
            if i == 0:
                return 1
            max_length = 1
            # 遍历0~i数, 若递增则长度加1
            for j in range(0,i):
                if nums[j] < nums[i]:
	                # 当前最大长度 = 前1序列最大长度 + 1
                    i_length = f(j) + 1
                    # 更新最大值
                    max_length = max(i_length, max_length)
            return max_length
        # 遍历从0~i的子序列(以i为尾) 取最大值返回
        return max(f(i) for i in range(len(nums)))
```


### 递推公式:

```Math
max_length = 1
for j in range(0,i):
	f(i) = max_length = max( f(j) + 1 , max_length) if nums[j] < nums[i] else max_length
```

### dp动态规划:
朴素递归推导：
```Python
class Solution:  
    def lengthOfLIS(self, nums: list[int]) -> int:  
        n = len(nums)  
        dp = [1]*n  
        for i in range(1,n):  
            max_length = 1  
            for j in range(0,i):  
                if nums[j] < nums[i]:
                    i_length = dp[j] + 1  
                    max_length = max(i_length, max_length)  
                dp[i] = max_length  
        return max(dp[i] for i in range(len(nums)))
```

使用递推公式推导 ~~(其实一样)~~：
```Python
class Solution:  
    def lengthOfLIS(self, nums: list[int]) -> int:  
        n = len(nums)  
        dp = [1]*n  
        for i in range(1,n):  
            max_length = 1  
            for j in range(0, i):  
                dp[i] = max_length = max(dp[j] + 1, max_length) if nums[j] < nums[i] else max_length  
        return max(dp[i] for i in range(len(nums)))
```