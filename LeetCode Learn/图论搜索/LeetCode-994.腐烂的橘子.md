---
aliases:
  - LeetCode-994
tags:
  - 图论搜索
  - BFS最短路径
difficulty: 2
日期: 2026-11-22
---
# 题目
## 描述
[LeetCode-994.腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/)

在给定的 `m x n` 网格 `grid` 中，每个单元格可以有以下三个值之一：

- 值 `0` 代表空单元格；
- 值 `1` 代表新鲜橘子；
- 值 `2` 代表腐烂的橘子。

每分钟，腐烂的橘子 **周围 4 个方向上相邻** 的新鲜橘子都会腐烂。

返回 _直到单元格中没有新鲜橘子为止所必须经过的最小分钟数。如果不可能，返回 `-1`_ 。

## 示例

**示例 1：**
	**![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2019/02/16/oranges.png)
	**输入：** `grid = [[2,1,1],[1,1,0],[0,1,1]]`
	**输出：** `4`

**示例 2：**
	**输入：** ``grid = [[2,1,1],[0,1,1],[1,0,1]]`
	**输出：** `-1`
	**解释：** `左下角的橘子（第 2 行， 第 0 列）永远不会腐烂，因为腐烂只会发生在 4 个方向上。`

**示例 3：**
	**输入：** `grid = [[0,2]]`
	**输出：** `0`
	**解释：** `因为 0 分钟时已经没有新鲜橘子了，所以答案就是 0 。`

```Python
class Solution:  
    def orangesRotting(self, grid: List[List[int]]) -> int:
```

# 代码
## 题解

```Python
from collections import deque  
  
class Solution:  
    def orangesRotting(self, grid: list[list[int]]) -> int:  
        rows = len(grid)  
        columns = len(grid[0])  
        count = 0  
        fresh_count = 0  
        queue = deque()  
        direction = [(-1,0),(1,0),(0,-1),(0,1)]  
        for row in range(rows):  
            for column in range(columns):  
                if grid[row][column] == 2:  
                    queue.append([row, column])  
                if grid[row][column] == 1:  
                    fresh_count += 1  
        while queue:
	        # 按层遍历橘子(与腐烂橘子相邻的 所有新鲜橘子) 
            for _ in range(len(queue)):  
                cur_row, cur_column = queue.popleft()  
                for d_row, d_column in direction:  
                    next_row = cur_row + d_row  
                    next_column = cur_column + d_column  
                    if next_row < 0 or rows <= next_row or next_column < 0 or columns <= next_column:  
                        continue  
                    if grid[next_row][next_column] != 1:  
                        continue  
                    fresh_count -= 1  
                    grid[next_row][next_column] = 2  
                    queue.append([next_row, next_column])  
            count += 1  
        if fresh_count!=0:  
            return -1  
        return count - 1 if count else 0
```

### 优化
```Python
from collections import deque  
  
class Solution:  
    def orangesRotting(self, grid: list[list[int]]) -> int:  
        rows = len(grid)  
        columns = len(grid[0])  
        count = 0  
        fresh_count = 0  
        queue = deque()  
        direction = [(-1,0),(1,0),(0,-1),(0,1)]  
        for row in range(rows):  
            for column in range(columns):  
                if grid[row][column] == 2:  
                    queue.append([row, column])  
                if grid[row][column] == 1:  
                    fresh_count += 1
        # 额外添加上:是否还有 新鲜橘子, 没有则不会再走一轮进行判断, 保证count正确
        while queue and fresh_count:  
            for _ in range(len(queue)):  
                cur_row, cur_column = queue.popleft()  
                for d_row, d_column in direction:  
                    next_row = cur_row + d_row  
                    next_column = cur_column + d_column  
                    if next_row < 0 or rows <= next_row or next_column < 0 or columns <= next_column:  
                        continue  
                    if grid[next_row][next_column] != 1:  
                        continue  
                    fresh_count -= 1  
                    grid[next_row][next_column] = 2  
                    queue.append([next_row, next_column])  
            count += 1  
        if fresh_count!=0:  
            return -1  
        return count
```