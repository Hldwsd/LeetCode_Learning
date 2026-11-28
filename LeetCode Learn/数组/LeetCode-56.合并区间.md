---
aliases:
  - LeetCode-56
tags:
  - 数组
  - 排序
difficulty: 2
日期: 2026-11-07
---
# 题目
## 描述
[LeetCode-56. 合并区间](https://leetcode.cn/problems/merge-intervals/)

以数组 `intervals` 表示若干个区间的集合，其中单个区间为 `intervals[i] = [starti, endi]` 。请你合并所有重叠的区间，并返回 _一个不重叠的区间数组，该数组需恰好覆盖输入中的所有区间_ 。

## 示例

**示例 1：**
	**输入：** `intervals = [[1,3],[2,6],[8,10],[15,18]]`
	**输出：** `[[1,6],[8,10],[15,18]]`
	**解释：** `区间 [1,3] 和 [2,6] 重叠, 将它们合并为 [1,6].`

**示例 2：**
	**输入：** `intervals = [[1,4],[4,5]]`
	**输出：** `[[1,5]]`
	**解释：** `区间 [1,4] 和 [4,5] 可被视为重叠区间。`

**示例 3：**
	**输入：** `intervals = [[4,7],[1,4]]`
	**输出：** `[[1,7]]`
	**解释：** `区间 [1,4] 和 [4,7] 可被视为重叠区间。`

```Python
class Solution:  
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
```

# 代码
## 题解
主要思路：
	判断 current右边界 与 next左边界 大小
	大：有重叠；小：无重叠
```Python
class Solution:  
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:  
        intervals.sort(key=lambda x: x[0])  
        merged = []  
        for rev in intervals:  
            # 如果列表为空，或者当前区间与上一区间不重合，直接添加  
            if not merged or merged[-1][1] < rev[0]:  
                merged.append(rev)  
            else:  
                # 否则可以与上一区间进行合并  
                merged[-1][1] = max(merged[-1][1], rev[1])  
        return merged
```

1. 拿到数组后先按照 *左边界* 排序：
	使用 `lambda` 简化代码 *(Pythonic-doge)* 
2. 写 `if` 条件时注意顺序：
	`if not merged or merged[-1][1] < rev[0]:`
	先会判断 `merged` 是否为空，若先写 `merged[-1][1] < rev[0]` 会因为 `merged` 无 `-1` 而报错