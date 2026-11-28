---
aliases:
  - LeetCode-167
tags:
  - 数组
  - 双指针
difficulty: 2
日期: 2026-11-03
---
# 题目
## 描述
[LeetCode-167.两数之和 II - 输入有序数组](https://leetcode.cn/problems/two-sum-ii-input-array-is-sort)

给你一个下标从 **1** 开始的整数数组 `numbers` ，该数组已按 **非递减顺序排列**。

请你从数组中找出满足相加之和等于目标数 `target` 的 **两个** 数。令这两个数分别是 `numbers[index1]` 和 `numbers[index2]` ，其中 `1 <= index1 < index2 <= numbers.length` 。

以长度为 2 的整数数组 `[index1, index2]` 的形式返回这两个整数的下标 `index1` 和 `index2`。

你可以假设每个输入 **只对应唯一的答案** ，而且你 **不可以** 重复使用相同的元素。

你所设计的解决方案必须只使用常数级的额外空间。

## 示例

**示例 1：**
	**输入：** `numbers = [2,7,11,15], target = 9`
	**输出：** `[1,2]`
	**解释：**  `2 与 7 之和等于目标数 9 。因此 index1 = 1, index2 = 2 。返回 [1, 2] 。`

**示例 2：**
	**输入：** `numbers = [2,3,4], target = 6`
	**输出：** `[1,3]`
	**解释：** `2 与 4 之和等于目标数 6 。因此 index1 = 1, index2 = 3 。返回 [1, 3] 。`

**示例 3：**
	**输入：** `numbers = [-1,0], target = -1`
	**输出：** `[1,2]`
	**解释：** `-1 与 0 之和等于目标数 -1 。因此 index1 = 1, index2 = 2 。返回 [1, 2] 。`

```Python
class Solution:  
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
```
# 代码
## 题解
使用双指针，前后指针往中间逼近
```Python
class Solution:  
    def twoSum(self, numbers: list[int], target: int) -> list[int]:  
        start = 0  
        end=len(numbers) - 1  
        while start < end:  
            sum=numbers[start] + numbers[end]  
            if sum == target:  
                return [start+1, end+1]  
            if sum > target:  
                end-=1  
            if sum < target:  
                start+=1
```

1. start 指向开头，end指向结尾
2. 题目说明列表是**非递减顺序排列**，则两指针对应的数和偏大，需要end往中间移；和偏小，需要start往中间移
3. 题目还说明：下标从 **1** 开始的整数数组 ，故`return [start+1, end+1]`需要+1
