---
aliases:
  - LeetCode-78
tags:
  - 回溯
  - 数组
difficulty: 2
日期: 2026-11-18
---
# 题目
## 描述
[LeetCode-78.子集](https://leetcode.cn/problems/subsets/description/)

给你一个整数数组 `nums` ，数组中的元素 **互不相同** 。返回该数组所有可能的子集（幂集）。

解集 **不能** 包含重复的子集。你可以按 **任意顺序** 返回解集。

## 示例

**示例 1：**
	**输入：** `nums = [1,2,3]`
	**输出：** `[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]`

**示例 2：**
	**输入：** `nums = [0]`
	**输出：** `[[],[0]]`

```Python
class Solution:  
    def subsets(self, nums: list[int]) -> list[list[int]]:
```

# 代码
## 题解一
**回溯法(多叉树)：**
```Python
class Solution:  
    def subsets(self, nums: list[int]) -> list[list[int]]:  
        res = []  
        path = []  
        def backtrack(start_index):
	        # 添加中间值: 每调用就添加一次
            res.append(path[:])
            # 递归跳出条件
            if start_index >= len(nums):  
                return
            for i in range(start_index, len(nums)):
	            # 添加
                path.append(nums[i])
                # 递归 
                backtrack(i+1)
                # 回溯
                path.pop()  
        backtrack(0)  
        return res
```

1. 添加条件：不在返回时添加，改在每次调用时添加
	以 `[1,2,3]` 为例：
	第一层：                             `[]`
	第二层：           `[1]       [2]       [3]`
	第三层：    `[1,2] [1,3]  [2,3]`
	第四层：  `[1,2,3]`
	- 中间位置是答案

## 题解二
选择法(二叉树)：
	把问题转化为 选不选择 添加
	以 `[1,2,3]` 为例：
	第一层：                                           `[]`
	第二层：                        `[1]                   []`
	第三层：         `[1,2]         [1]         [2]      []`
	第四层：`[1,2,3] [1,2]  [1,3] [1]   [2,3] [2]  [3] []`
```Python
class Solution:  
    def subsets(self, nums: list[int]) -> list[list[int]]:  
        res = []  
        path = []  
        def backtrack(start_index):  
            if start_index >= len(nums):  
                res.append(path[:])  
                return  
            backtrack(start_index + 1)  
            path.append(nums[start_index])  
            backtrack(start_index + 1)  
            path.pop()  
        backtrack(0)  
        return res
```