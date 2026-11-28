---
aliases:
  - LeetCode-39
tags:
  - 回溯
  - 数组
difficulty: 2
日期: 2026-11-18
---
# 题目
## 描述
[LeetCode-39.组合总和](https://leetcode.cn/problems/combination-sum/)

给你一个 **无重复元素** 的整数数组 `candidates` 和一个目标整数 `target` ，找出 `candidates` 中可以使数字和为目标数 `target` 的 所有 **不同组合** ，并以列表形式返回。你可以按 **任意顺序** 返回这些组合。

`candidates` 中的 **同一个** 数字可以 **无限制重复被选取** 。如果至少一个数字的被选数量不同，则两种组合是不同的。 

对于给定的输入，保证和为 `target` 的不同组合数少于 `150` 个。

## 示例

**示例 1：**
	**输入：** `candidates = [2,3,6,7], target = 7`
	**输出：** `[[2,2,3],[7]]`
	**解释：**
	2 和 3 可以形成一组候选，2 + 2 + 3 = 7 。注意 2 可以使用多次。
	7 也是一个候选， 7 = 7 。
	仅有这两种组合。

**示例 2：**
	**输入:**  `candidates = [2,3,5], target = 8`
	**输出:** `[[2,2,2,2],[2,3,3],[3,5]]`

**示例 3：**
	**输入:**  `candidates = [2], target = 1`
	**输出:**  `[]`

```Python
class Solution:  
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
```

# 代码
## 题解一
**回溯法(多叉树)：**
```Python
class Solution:  
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:  
        res = []  
        path = []  
        def backtrack(sum, start_index):  
            if sum == target:  
                res.append(path[:])  
                return  
            if sum > target:  
                return
            for i in range(start_index, len(candidates)):
                path.append(candidates[i])
                # 递归传参
                backtrack(sum + candidates[i], i)  
                path.pop()  
        backtrack(0, 0)  
        return res
```

1. 递归传参时：注意传入 *当前列表和* 与 *i* ，`i` 不能为 `i+1` 和 `start_index`
	- `candidates` 中的 **同一个** 数字可以 **无限制重复被选取** ，所以可以从当前值开始继续
	以 `[1,2]` 为例：
	第一层：                                     `[]`
	第二层：                         `[1]             [2]`
	第三层：          `[1,1]         [1,2]     [2,2] `
	第四层：  `[1,1,1] [1,1,2]   [1,2,2]   [2,2,2]`

### 优化
回溯+剪枝：
```Python
class Solution:  
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:  
        res = []  
        path = []
        # 先排序
        candidates.sort()  
        def backtrack(sum, start_index):  
            if sum == target:  
                res.append(path[:])  
                return  
            for i in range(start_index, len(candidates)):
	            # 剪枝
                if sum + candidates[i] > target:  
                    return  
                path.append(candidates[i])  
                backtrack(sum + candidates[i], i)  
                path.pop()  
        backtrack(0, 0)  
        return res
```

## 题解二
选择法(二叉树)：
	把问题转化为 选不选择 添加"1、2"
	第一层：                        `[]`
	第二层：             `[1]         []`
	第三层：`[1,1] [1,2] [1]  [2] []`
```Python
class Solution:  
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:  
        res = []  
        path = []  
        def backtrack(sum, index):  
            if sum == target:  
                res.append(path[:])  
                return  
            if index >= len(candidates) or sum > target:  
                return  
            path.append(candidates[index])
            # 选
            backtrack(sum + candidates[index], index)
            path.pop()
            # 不选
            backtrack(sum, index + 1)  
        backtrack(0, 0)  
        return res
```

1. 注意
	1. 选的时候 `backtrack(sum + candidates[index], index)` index 不要 +1
	2. 不选的时候 `backtrack(sum, index + 1)` `sum` 不需要 `+` , `index` 往后 ==跳过这个数==

### 优化
剪枝：
```Python
class Solution:  
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:  
        res = []  
        path = []
        # 先排序
        candidates.sort()  
        def backtrack(sum, index):  
            if sum == target:  
                res.append(path[:])  
                return  
            if index >= len(candidates):  
                return
            # 剪枝
            if sum + candidates[index] > target:  
                return  
            path.append(candidates[index])  
            backtrack(sum + candidates[index], index)  
            path.pop()  
            backtrack(sum, index + 1)  
        backtrack(0, 0)  
        return res
```