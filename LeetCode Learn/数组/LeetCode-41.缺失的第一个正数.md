---
aliases:
  - LeetCode-41
tags:
  - 数组
  - 哈希表
difficulty: 3
日期: 2026-11-08
---
# 题目
## 描述
[LeetCode-41. 缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/description/)

给你一个未排序的整数数组 `nums` ，请你找出其中没有出现的最小的正整数。

请你实现时间复杂度为 `O(n)` 并且只使用常数级别额外空间的解决方案。

## 示例

**示例 1：**
	**输入：** `nums = [1,2,0]`
	**输出：** `3`
	**解释：** `范围 [1,2] 中的数字都在数组中。`

**示例 2：**
	**输入：** `nums = [3,4,-1,1]`
	**输出：** `2`
	**解释：** `1 在数组中，但 2 没有。`

**示例 3：**
	**输入：** `nums = [7,8,9,11,12]`
	**输出：** `1`
	**解释：** `最小的正数 1 没有出现。`

```Python
class Solution:  
    def firstMissingPositive(self, nums: list[int]) -> int:
```

# 代码
## 题解
==原地哈希==：
	不创建额外哈希表，在原来表上按 *索引* 哈希
```Python
class Solution:  
    def firstMissingPositive(self, nums: list[int]) -> int:  
        # 原地哈希  
        i=0  
        while i<len(nums):  
            if 1<=nums[i]<=len(nums) and nums[i]!=nums[nums[i]-1]:  
                nums[nums[i]-1],nums[i]=nums[i],nums[nums[i]-1]  
            else:  
                i += 1  
        for i in range(len(nums)):  
            if nums[i]!=i+1:  
                return i+1  
        return len(nums)+1
```

1. **重排序**：遍历原数列，把原表按：`索引 +1 = 数值` 的规律重排序
	例：`[2,4,-1,1]`
	1. 制定 **交换条件** ：相同时不交换，超过数组长度、小于1不交换
	2. 符合条件

| 索引  |  0  |  1  |  2  |  3  |
| :-: | :-: | :-: | :-: | :-: |
| 数值  |  3  |  4  | -1  |  1  |
|     |     |     |     |     |
| 索引  |  0  |  1  |  2  |  3  |
| 数值  |  1  |  2  | -1  |  4  |
