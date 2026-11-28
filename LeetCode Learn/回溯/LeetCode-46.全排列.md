---
aliases:
  - LeetCode-46
tags:
  - 回溯
  - 哈希表
difficulty: 2
日期: 2026-11-17
---
# 题目
## 描述
[LeetCode-46.全排列](https://leetcode.cn/problems/permutations/description/)

给定一个不含重复数字的数组 `nums` ，返回其 _所有可能的全排列_ 。你可以 **按任意顺序** 返回答案。

## 示例

**示例 1：**
	**输入：** `nums = [1,2,3]`
	**输出：** `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`

**示例 2：**
	**输入：** `nums = [0,1]`
	**输出：** `[[0,1],[1,0]]`

**示例 3：**
	**输入：** `nums = [1]`
	**输出：** `[[1]]`

```Python
class Solution:  
    def permute(self, nums: list[int]) -> list[list[int]]:
```

# 代码
## 题解
回溯 + 哈希表：
	回溯——回溯遍历到底的数组，哈希表——记录存在过的数字
```Python
class Solution:  
    def permute(self, nums: list[int]) -> list[list[int]]:  
        used = [False]*len(nums)  
        result = []  
        path = []  
        def backtrack():  
            if len(path)==len(nums):  
                result.append(path.copy())  
                return  
            for i in range(len(nums)):  
                if used[i]:  
                    continue  
                path.append(nums[i])  
                used[i] = True  
                backtrack()  
                path.pop()  
                used[i] = False  
        backtrack()  
        return result
```

1. 创建 `used` 哈希表：记录存在过的数字
2. 创建递归
	1. 递归出口：数组长度 = 数字长度，用 `result` 记录数组
	2. 主程序：
		1. for循环找数字，利用哈希表快速判断是否存在
		2. 不存在时添加进 `path`，改哈希表对应值 (若全部都存在，自动进入递归出口)
	3. 调用递归 (例：1, 2, 3)
		1. 找全退出本轮递归 `[1,2,3]` (满足长度条件结束的) 后，去除末尾数字 `[1,2]`，改哈希表对应值
		2. 执行完 *第一步* 后，本轮递归再次结束，再次跳到上层递归，去除末尾数字，改哈希表对应值 `[1]`