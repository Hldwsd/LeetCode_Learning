---
aliases:
  - LeetCode-79
tags:
  - 回溯
difficulty: 2
日期: 2026-11-20
---
# 题目
## 描述
[LeetCode-79.单词搜索](https://leetcode.cn/problems/word-search/description/)

给定一个 `m x n` 二维字符网格 `board` 和一个字符串单词 `word` 。如果 `word` 存在于网格中，返回 `true` ；否则，返回 `false` 。

单词必须按照字母顺序，通过相邻的单元格内的字母构成，其中“相邻”单元格是那些水平相邻或垂直相邻的单元格。同一个单元格内的字母不允许被重复使用。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/11/04/word2.jpg)
	**输入：** `board = [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']], word = "ABCCED"`
	**输出：** `true`

**示例 2：**
	![](https://assets.leetcode.com/uploads/2020/11/04/word-1.jpg)
	**输入：** `board = [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']], word = "SEE"`
	**输出：** `true`

**示例 3：**
	![](https://assets.leetcode.com/uploads/2020/10/15/word3.jpg)
	**输入：** `board = [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']], word = "ABCB"`
	**输出：** `false`

```Python
class Solution:  
    def exist(self, board: list[list[str]], word: str) -> bool:
```

# 代码
## 题解
**回溯法(多叉树)：**
```Python
class Solution:  
    def exist(self, board: list[list[str]], word: str) -> bool:  
        lines = len(board[0])  
        rows = len(board)
        # 传参: 列，行，当前字母索引
        def search(line, row, i):
	        # 使用 长度相等 代指 找到全部匹配
            if i == len(word):  
                return True
            # 超过边界时 False
            if line < 0 or line >= lines or row < 0 or row >= rows:  
                return False
            # 选到选过的时 False
            if board[row][line] == "#":  
                return False
            # 选到不相关的 False
            if board[row][line] != word[i]:  
                return False  
			
			# 使用中间变量存储当前值 为回溯做准备
            temp = board[row][line]
            # 把选过的位置使用 # 代替
            board[row][line] = "#"
            found = (
            # 上
            search(line, row - 1, i + 1) or
            # 下
            search(line, row + 1, i + 1) or
            # 左
            search(line - 1, row, i + 1) or
            # 右
            search(line + 1, row, i + 1)  
            )
            # 回溯
            board[row][line] = temp  
			
			# 返回结果
            return found  
		# 遍历每格, 寻找第一个字母
        for row in range(rows):  
            for line in range(lines):
	            # 找到第一个字母时, 进入递归
                if board[row][line] == word[0] and search(line, row, 0):  
                    return True  
        return False
```

### 优化
剪枝：
	部分代码
```Python
# 统计目标单词中每个字母的数量  
word_counts = Counter(word)  
  
# 神技一: 频率核对(验资)  
# 如果单词里某个字母的需求量,超过了迷宫里的存货量,直接判死刑  
for char, count in word_counts.items():  
    if board_counts[char] < count:  
        return False  
  
# 神技二:捏软柿子(首尾反转优化)  
# 如果单词首字母在迷宫里泛滥,而尾字母很稀缺,就把单词倒过来找!  
if board_counts[word[0]] > board_counts[word[-1]]:  
    word = word[::- 1]
```
