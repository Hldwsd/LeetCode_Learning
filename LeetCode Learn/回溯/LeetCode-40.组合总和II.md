---
aliases:
  - LeetCode-40
tags:
  - 回溯
  - 数组
difficulty: 2
日期: 2026-11-19
---
# 题目
## 描述
[LeetCode-40.组合总和II](https://leetcode.cn/problems/combination-sum-ii/)

给定一个候选人编号的集合 `candidates` 和一个目标数 `target` ，找出 `candidates` 中所有可以使数字和为 `target` 的组合。

`candidates` 中的每个数字在每个组合中只能使用 **一次** 。

**注意：**解集不能包含重复的组合。

## 示例

**示例 1：**
	**输入:**  `candidates = [10,1,2,7,6,1,5], target = 8,`
	**输出:**
	```[
	[1,1,6],
	[1,2,5],
	[1,7],
	[2,6]
	]```

**示例 2：**
	**输入:**  `candidates = [2,5,2,1,2], target = 5,`
	**输出:**
	```[
	[1,2,2],
	[5]
	]```

```Python
class Solution:  
    def combinationSum2(self, candidates: list[int], target: int) -> list[list[int]]:
```

# 代码
## 题解
**回溯 + 剪枝**：
```Python
class Solution:  
    def combinationSum2(self, candidates: list[int], target: int) -> list[list[int]]:  
        path = []  
        res = []  
        candidates.sort()  
        def backtrack(cur_sum, start_index):  
            if cur_sum == target:  
                res.append(path[:])  
                return  
            for i in range(start_index, len(candidates)):  
                if candidates[i] + cur_sum > target:  
                    return
                # 如果当前元素不是本层第一个元素，并且它和前一个元素值相同，那么跳过它
                # 选的数字要大于等于上一轮的基准, 并且 前轮 后轮 值要不同
                if i > start_index and candidates[i] == candidates[i - 1]:  
                    continue
                path.append(candidates[i])
                backtrack(candidates[i] + cur_sum, i + 1)  
                path.pop()  
        backtrack(0, 0)  
        return res
```

1. 当 `sum` 大于 `target` 时直接剪枝
2. 保证每次重复时组合唯一(例：`[1,2a,2b]` 5)：
	1. 判断 *前轮* == *后轮* ：
		本意：防止出现**不同顺序**的相同数组；新问题：若数组包含两相同数字则会会被去除
		`[]`
	2. 解决：
		每轮 `for` 从 *前轮数字* 继续，防止相同元素选中进入该 `if` 被 `continue`
		`[1,2a,2b]`
	
		例：`[1,2a,2b,2c,5] 5`
		每层第一个如果与前一个数相同可取，除了每层第一个其余都不可
		`[1,2a,2b] 可(此层第一个)`
		`[1,2a,2b,2c,5] 超(此层第一个)`
		`[1,2a,2c] 不可(此层第二个)`
		`[1,2a,5] 超`
	