---
aliases:
  - LeetCode-704
tags:
  - 数组
  - 二分查找
difficulty: 1
日期: 2026-11-05
---
# 题目
## 描述
[LeetCode-704. 二分查找](https://leetcode.cn/problems/binary-search/)

给定一个 `n` 个元素有序的（升序）整型数组 `nums` 和一个目标值 `target`  ，写一个函数搜索 `nums` 中的 `target`，如果 `target` 存在返回下标，否则返回 `-1`。

你必须编写一个具有 `O(log n)` 时间复杂度的算法。

## 示例

**示例 1：**
	**输入:** `nums = [-1,0,3,5,9,12], target = 9`
	**输出:** `4`
	**解释:** `9 出现在 nums 中并且下标为 4`

**示例 2：**
	**输入:** `nums = [-1,0,3,5,9,12], target = 2`
	**输出:** `-1`
	**解释:** `2 不存在 nums 中因此返回 -1`

```Python
class Solution:  
    def search(self, nums: list[int], target: int) -> int:
```

# 代码
## 题解

```Python
class Solution:  
    def search(self, nums: list[int], target: int) -> int:  
        mid = 0  
        start = 0  
        end = len(nums)  
        while start<end:  
            mid = (start+end) // 2  
            if target == nums[mid]:  
                return mid  
            elif target < nums[mid]:  
                end = mid  
            else:  
	            # 从中间开始时索引要+1*
                start = mid + 1  
        return -1
```
**特别注意**：==start = mid + 1==