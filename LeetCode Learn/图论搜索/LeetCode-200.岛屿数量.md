---
aliases:
  - LeetCode-200
tags:
  - 图论搜索
difficulty: 2
日期: 2026-11-21
---
# 题目
## 描述
[LeetCode-200.岛屿数量](https://leetcode.cn/problems/number-of-islands/)

给你一个由 `'1'`（陆地）和 `'0'`（水）组成的的二维网格，请你计算网格中岛屿的数量。

岛屿总是被水包围，并且每座岛屿只能由水平方向和/或竖直方向上相邻的陆地连接形成。

此外，你可以假设该网格的四条边均被水包围。

## 示例

**示例 1：**
	**输入：** `grid = [`
	  `['1','1','1','1','0'],`
	  `['1','1','0','1','0'],`
	  `['1','1','0','0','0'],`
	  `['0','0','0','0','0']`
	`]`
	**输出：**1

**示例 2：**
	**输入：** `grid = [`
	  `['1','1','0','0','0'],`
	  `['1','1','0','0','0'],`
	  `['0','0','1','0','0'],`
	  `['0','0','0','1','1']`
	`]`
	**输出：** `3`

```Python
class Solution:  
    def numIslands(self, grid: List[List[str]]) -> int:
```

# 代码
## 题解
**深度优先搜索:**
	找到一块岛全变成水，接着找下一块
```Python
class Solution:  
    def numIslands(self, grid: list[list[str]]) -> int:  
        rows = len(grid)  
        lines = len(grid[0])  
        count = 0  
        def search(row, line):  
            if row < 0 or row >= rows or line < 0 or line >= lines:  
                return
            # 周围是水返回
            if grid[row][line] == "0":  
                return  
			
			# 把岛变成水
            grid[row][line] = "0"
            # 像四个方向递归
            search(row - 1, line)  
            search(row + 1, line)  
            search(row, line - 1)  
            search(row, line + 1)  
		
		#寻找岛
        for row in range(rows):  
            for line in range(lines):
	            # 找到岛进入函数:变成水, 计数器+1  
                if grid[row][line] == "1":  
                    search(row, line)  
                    count += 1  
        return count
```
