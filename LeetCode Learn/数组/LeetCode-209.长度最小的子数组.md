---
aliases:
  - LeetCode-209
tags:
  - 数组
  - 滑动窗口
  - 快慢指针
  - 双指针
difficulty: 2
日期: 2026-11-03
---
# 题目
## 描述
[LeetCode-209.长度最小的子数组](https://leetcode.cn/problems/minimum-size-subarray-sum/description/)

给定一个含有 `n` 个正整数的数组和一个正整数 `target` **。**

找出该数组中满足其总和大于等于 `target` 的长度最小的 **子数组** `[numsl, numsl+1, ..., numsr-1, numsr]` ，并返回其长度。如果不存在符合条件的子数组，返回 `0` 。
## 示例

**示例 1：**
	**输入：** `target = 7, nums = [2,3,1,2,4,3]`
	**输出：** `2`
	**解释：** `子数组 [4,3] 是该条件下的长度最小的子数组。`

**示例 2：**
	**输入：** `target = 4, nums = [1,4,4]`
	**输出：** `1`

**示例 3：**
	**输入：** `target = 11, nums = [1,1,1,1,1,1,1,1]`
	**输出：** `0`

```Python
class Solution:  
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:
```

# 代码
## 题解
滑动窗口：不满足条件时，快指针探路；满足条件时，慢指针移动
```Python
class Solution:  
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:  
	    # length定为无限长
        length = float("inf")  
        fast = 0  
        slow = 0  
        my_sum = 0  
        while fast < len(nums):  
            my_sum += nums[fast]  
            while my_sum >= target:  
                my_sum -= nums[slow]
                # length取最小  
                length = min(fast - slow + 1, length)  
                slow += 1  
            fast += 1  
        return length if length != float("inf") else 0
```

1.  题目说明：不存在符合条件的子数组时，返回0。return时要包含不符合条件的0