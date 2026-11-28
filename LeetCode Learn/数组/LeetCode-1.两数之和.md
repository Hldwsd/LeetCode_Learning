---
aliases:
  - LeetCode-1
tags:
  - 数组
  - 哈希表
difficulty: 1
日期: 2026-11-03
---
# 题目
## 描述
[LeetCode-1.两数之和](https://leetcode.cn/problems/two-sum/description/)

给定一个整数数组 `nums` 和一个整数目标值 `target`，请你在该数组中找出 **和为目标值** _`target`_  的那 **两个** 整数，并返回它们的数组下标。

你可以假设每种输入只会对应一个答案，并且你不能使用两次相同的元素。

你可以按任意顺序返回答案。

## 示例

**示例 1：**
	**输入：** `nums = [2,7,11,15], target = 9`
	**输出：** `[0,1]`
	**解释：** `因为 nums[0] + nums[1] == 9 ，返回 [0, 1] 。`

**示例 2：**
	**输入：** `nums = [3,2,4], target = 6`
	**输出：** `[1,2]`

**示例 3：**
	**输入：** `nums = [3,3], target = 6`
	**输出：** `[0,1]`

```Python
class Solution:  
    def twoSum(self, nums: list[int], target: int) -> list[int]:
```

# 代码
## 题解一
~~使用两个for遍历列表加if判断~~
## 题解二
使用哈希表
```Python
class Solution:  
    def twoSum(self, nums: list[int], target: int) -> list[int]:  
        hash_table = {}
        # 第一遍遍历
        for index,num1 in enumerate(nums):  
            hash_table[num1] = index 
        # 第二遍遍历 
        for index, num1 in enumerate(nums):  
            num2 = target - num1  
            if num2 in hash_table and hash_table[num2] != index:  
                return [index, hash_table[num2]]
```
第一遍遍历，把元素添加进哈希表
第二遍遍历，把元素与表内元素进行比较，返回符合条件的数组

### 优化方案
```Python
def twoSum(self, nums: list[int], target: int) -> list[int]:  
    hash_table = {}  
    for index,num1 in enumerate(nums):  
        num2 = target - num1  
        if num2 in hash_table and index != hash_table[num2]:  
            return [hash_table[num2], index]  
        # 若该语句在返回语句前，则会提前添加进哈希表，若列表包含两个相同元素(nums=[3,3])，会因为key相同而覆盖value，导致表里只有一个数据，进而无输出  
        hash_table[num1] = index
```
利用创建哈希表时的遍历，边加边判断，返回符合条件的数组