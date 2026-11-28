---
aliases:
  - LeetCode-77
tags:
  - 回溯
difficulty: 2
日期: 2026-11-17
---
# 题目
## 描述
[LeetCode-77.组合](https://leetcode.cn/problems/combinations/description/)

给定两个整数 `n` 和 `k`，返回范围 `[1, n]` 中所有可能的 `k` 个数的组合。

你可以按 **任何顺序** 返回答案。

## 示例

**示例 1：**
	**输入：** `n = 4, k = 2`
	**输出：**
	```[
	  [2,4],
	  [3,4],
	  [2,3],
	  [1,2],
	  [1,3],
	  [1,4],
	]```

**示例 2：**
	**输入：** `n = 1, k = 1`
	**输出：** `[[1]]`

```Python
class Solution:  
    def combine(self, n: int, k: int) -> list[list[int]]:
```

# 代码
## 题解一
**回溯法(多叉树)：**
	第一层：                           `[]`
	第二层：      `[1]               [2]      [3]`
	第三层：`[1,2] [1,3] [1,4] [2,3] [2,4] [3,4]`
	递归 传入当前状态(当前已选的)、下轮开始状态(下轮只能选后面的)
```Python
class Solution:  
    def combine(self, n: int, k: int) -> list[list[int]]:  
        result = []  
        def backtrack(path, start_index):
            if len(path) == k:
	            # 二轮:[1, 2]满足条件，添加列表，注意 深拷贝
                result.append(path[:])
                # 二轮:递归结束，返回一轮
                return  
            # 一轮:(0, 4);二轮:(1, 4)
            for i in range(start_index, n):
	            # 一轮:给列表添加[1];二轮:继续添加[1, 2];回溯后:[1, 3]
                path.append(i+1)
                # 一轮:开始递归([1], 1);二轮:([1, 2], 2);三轮:[[1,3], 3]
                backtrack(path, i+1)
                # 二轮返回后 回溯path [1, 2] => [1],继续for
                path.pop()  
        backtrack([], 0)  
        return result
```

1. 满足条件，添加列表时：注意要添加 **深拷贝** 的数组 `path[:]`
	- 不深拷贝时：传入的是 `path` 的地址，后面递归需要 回溯 `path` 会改变已经传入 `result` 的列表
2. for循环 给 "多叉树" **扩展层**，递归给 "多叉树" **延申层**

## 题解二
选择法(二叉树)：
	把问题转化为 选不选择 添加"1、2、3..."
	第一层：                `[]`
	第二层：        `[1]     []`
	第三层：`[1, 2] [1] [2] []`
```Python
class Solution:  
    def combine(self, n: int, k: int) -> list[list[int]]:  
        result = []  
        path = []  
        def backtrack(start_num):
	        # 满足条件时添加 result  
            if len(path) == k:  
                result.append(path[:])  
                return  
            # 指针超过索引时退出
            if start_num > n:  
                return
            path.append(start_num)  
            # 选择 添加
            backtrack(start_num+1)  
            path.pop() 
            # 选择 不添加: append后pop
            backtrack(start_num+1)  
        backtrack(1)  
        return result
```

### 优化
回溯+剪枝：
```Python
class Solution:  
    def combine(self, n: int, k: int) -> list[list[int]]:  
        res = []  
        path = []  
        def backtrack(start_index):  
            if len(path)==k:  
                res.append(path[:])  
                return  
            need = k - len(path)  
            for i in range(start_index, n - need + 1):  
                path.append(i+1)  
                backtrack(i+1)  
                path.pop()  
        backtrack(0)  
        return res
```

1. 剪枝：把循环剩下的数凑满足够 `k` 个
	当前：`len(path)` + 右开 - `start_index` + 1 = `k`