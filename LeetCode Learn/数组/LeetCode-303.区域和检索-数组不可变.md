---
aliases:
  - LeetCode-303
tags:
  - 数组
  - 前缀和
difficulty: 1
日期: 2026-11-06
---
# 题目
## 描述
[LeetCode-303. 区域和检索 - 数组不可变](https://leetcode.cn/problems/range-sum-query-immutable/description/)

给定一个整数数组  `nums`，处理以下类型的多个查询:

1. 计算索引 `left` 和 `right` （包含 `left` 和 `right`）之间的 `nums` 元素的 **和** ，其中 `left <= right`

实现 `NumArray` 类：

- `NumArray(int[] nums)` 使用数组 `nums` 初始化对象
- `int sumRange(int left, int right)` 返回数组 `nums` 中索引 `left` 和 `right` 之间的元素的 **总和** ，包含 `left` 和 `right` 两点（也就是 `nums[left] + nums[left + 1] + ... + nums[right]` )
## 示例

**示例 1：**
	**输入：**
	`["NumArray", "sumRange", "sumRange", "sumRange"]`
	`[[[-2, 0, 3, -5, 2, -1]], [0, 2], [2, 5], [0, 5]]`
	**输出：**
	`[null, 1, -1, -3]`
	**解释：**
	`NumArray numArray = new NumArray([-2, 0, 3, -5, 2, -1]);`
	`numArray.sumRange(0, 2); // return 1 ((-2) + 0 + 3)`
	`numArray.sumRange(2, 5); // return -1 (3 + (-5) + 2 + (-1)) `
	`numArray.sumRange(0, 5); // return -3 ((-2) + 0 + 3 + (-5) + 2 + (-1))`

**示例 2：**
	**输入：** 
	`NumArray([0, 1, 2, 3, 4, 5, 6])`
	`left=4,right=6`
	**输出：** `15`

```Python
class NumArray:  
    def __init__(self, nums: list[int]):  
	    
    def sumRange(self, left: int, right: int) -> int:
```

# 代码
## 题解
传入参数时创建**前缀和**列表
```Python
class NumArray:  
    def __init__(self, nums: list[int]):  
	    # 预分配空间，节省资源
        self.preSum=[0]*(len(nums)+1)  
        for i in range(len(nums)):  
            self.preSum[i+1]=self.preSum[i]+nums[i]   
  
    def sumRange(self, left: int, right: int) -> int:  
        return self.preSum[right+1]-self.preSum[left]
```
1. 注意前缀和列表创建的长度：原列表长度+1（第一个元素存放 *第0号元素* 的Sum）