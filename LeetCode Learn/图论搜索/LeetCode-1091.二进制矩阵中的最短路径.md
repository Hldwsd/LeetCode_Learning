---
aliases:
  - LeetCode-1091
tags:
  - 图论搜索
  - BFS最短路径
difficulty: 2
日期: 2026-11-23
---
# 题目
## 描述
[LeetCode-1091.二进制矩阵中的最短路径](https://leetcode.cn/problems/shortest-path-in-binary-matrix/description/)

给你一个 `n x n` 的二进制矩阵 `grid` 中，返回矩阵中最短 **畅通路径** 的长度。如果不存在这样的路径，返回 `-1` 。

二进制矩阵中的 畅通路径 是一条从 **左上角** 单元格（即，`(0, 0)`）到 右下角 单元格（即，`(n - 1, n - 1)`）的路径，该路径同时满足下述要求：

- 路径途经的所有单元格的值都是 `0` 。
- 路径中所有相邻的单元格应当在 **8 个方向之一** 上连通（即，相邻两单元之间彼此不同且共享一条边或者一个角）。

**畅通路径的长度** 是该路径途经的单元格总数。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2021/02/18/example1_1.png)
	**输入：** `grid = [[0,1],[1,0]]`
	**输出：** `2`

**示例 2：**
	![](https://assets.leetcode.com/uploads/2021/02/18/example2_1.png)
	**输入：** `grid = [[0,0,0],[1,1,0],[1,1,0]]`
	**输出：** `4`

**示例 3：**
	**输入：** `grid = [[1,0,0],[1,1,0],[1,1,0]]`
	**输出：** `-1`

```Python
class Solution:  
    def shortestPathBinaryMatrix(self, grid: list[list[int]]) -> int:
```

# 代码
## 题解
**广度优先搜索:**
	**最短路径 -> BFS**
BFS 模板
```伪代码
队列存 (i, j, dist)
入队起点(若为1直接 -1)
while 队列非空:
    弹出 (i,j,d)
    如果 (i,j) 是终点: return d
    对 8 个方向:
        越界 / 是1 / 已访问 → 跳过
        标记已访问
        入队 (ni, nj, d+1)
return -1
```

```Python
from collections import deque  
class Solution:  
    def shortestPathBinaryMatrix(self, grid: list[list[int]]) -> int:  
        n = len(grid)  
        if grid[0][0] == 1 or grid[-1][-1] == 1:  
            return -1  
        directions = [(0,1),(0,-1),(1,0),(-1,0),(1,1),(1,-1),(-1,-1),(-1,1)]  
        res = 1  
        queue = deque()  
        queue.append((0,0))  
        grid[0][0] = 1
        while queue:  
            for _ in range(len(queue)):  
                row, column = queue.popleft()  
                if row == n - 1 and column == n - 1:  
                    return res  
                for dr in directions:  
                    next_row = dr[0] + row  
                    next_column = dr[1] + column  
                    if next_row >= n or next_row < 0 or next_column >= n or next_column < 0 or grid[next_row][next_column] == 1:
                        continue  
                    grid[next_row][next_column] = 1  
                    queue.append((next_row, next_column))  
            res += 1  
        # 遍历完 仍然没到终点 返回 -1
        return -1
```
