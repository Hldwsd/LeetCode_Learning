---
aliases:
  - LeetCode-130
tags:
  - 图论搜索
difficulty: 2
日期: 2026-11-21
---
# 题目
## 描述
[LeetCode-130.被围绕的区域](https://leetcode.cn/problems/surrounded-regions/)

给你一个 `m x n` 的矩阵 `board` ，由若干字符 `'X'` 和 `'O'` 组成，**捕获** 所有 **被围绕的区域**：

- **连接：** 一个单元格与水平或垂直方向上相邻的单元格连接。
- **区域：连接所有** `'O'` 的单元格来形成一个区域。
- **围绕：** 如果一个区域中的所有 `'O'` 单元格都不在棋盘的边缘，则该区域被包围。这样的区域 **完全** 被 `'X'` 单元格包围。

通过 **原地** 将输入矩阵中的所有 `'O'` 替换为 `'X'` 来 **捕获被围绕的区域**。你不需要返回任何值。

## 示例

**示例 1：**
	**输入：** `board = [['X','X','X','X'],['X','O','O','X'],['X','X','O','X'],['X','O','X','X']]`
	**输出：** `[['X','X','X','X'],['X','X','X','X'],['X','X','X','X'],['X','O','X','X']]`
	**解释：**
	![](https://pic.leetcode.cn/1718167191-XNjUTG-image.png)
	在上图中，底部的区域没有被捕获，因为它在 board 的边缘并且不能被围绕。

**示例 2：**
	**输入：** `board = [['X']]`
	**输出：** `[['X']]`

```Python
class Solution:  
    def solve(self, board: list[list[str]]) -> None:  
        """
        Do not return anything, modify board in-place instead.
		"""
```

# 代码
## 题解
**边界反向搜索:**
	寻找边界为 O 的情况并标记，最后遍历时还原
```Python
class Solution:  
    def solve(self, board: list[list[str]]) -> None:  
        """  
        Do not return anything, modify board in-place instead.
		"""        
		rows = len(board)  
        lines = len(board[0])
        # 递归标记 边界O
        def dfs(row, line):  
            if row < 0 or row >= rows or line < 0 or line >= lines:  
                return  
            if board[row][line] != "O":  
                return  
            board[row][line] = "#"  
            dfs(row + 1, line)  
            dfs(row - 1, line)  
            dfs(row, line + 1)  
            dfs(row, line - 1) 
        
        # 边界为O 标记为#
        for row in range(rows):  
            if board[row][0] == "O":  
                dfs(row, 0)  
            if board[row][lines - 1] == "O":  
                dfs(row, lines - 1)  
        for line in range(lines):  
            if board[0][line] == "O":  
                dfs(0, line)  
            if board[rows - 1][line] == "O":  
                dfs(rows - 1, line)  
		
		# 遍历把O 替换X, 把# 替换O
        for row in range(rows):  
            for line in range(lines):  
                if board[row][line] == "O":  
                    board[row][line] = "X"  
                elif board[row][line] == "#":  
                    board[row][line] = "O"  
        return board
```
