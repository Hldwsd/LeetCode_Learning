---
aliases:
  - LeetCode-59
tags:
  - 数组
  - 矩阵
  - 模拟
difficulty: 2
日期: 2026-11-05
---
# 题目
## 描述
[LeetCode-59. 螺旋矩阵 II](https://leetcode.cn/problems/spiral-matrix-ii/description/)

给你一个正整数 `n` ，生成一个包含 `1` 到 `n2` 所有元素，且元素按顺时针顺序螺旋排列的 `n x n` 正方形矩阵 `matrix` 。
## 示例

**示例 1：**
![259](https://assets.leetcode.com/uploads/2020/11/13/spiraln.jpg)
	**输入：** `n = 3`
	**输出：** `[[1,2,3],[8,9,4],[7,6,5]]`

**示例 2：**
	**输入：** `n = 1`
	**输出：** `[[1]]`


```Python
class Solution:  
    def generateMatrix(self, n: int) -> list[list[int]]:
```

# 代码
## 题解一
按照题目模拟需求：使用for填充矩阵
```Python
class Solution:  
    def generateMatrix(self, n: int) -> list[list[int]]:  
        count=1  
        start_index=0  
        mat=[[0]*n for _ in range(n)]  
        while count<n**2:  
            for j in range(start_index,n-1-start_index):  
                mat[start_index][j]=count  
                count+=1  
            for i in range(start_index,n-1-start_index):  
                mat[i][n-1-start_index]=count  
                count+=1  
            for j in range(n-1-start_index,start_index,-1):  
                mat[n-1-start_index][j]=count  
                count+=1  
            for i in range(n-1-start_index,start_index,-1):  
                mat[i][start_index]=count  
                count+=1  
            start_index+=1  
        if n%2==1:  
            mat[n//2][n//2]=count  
        return mat
```
1. 注意：边界是否越界情况，要-1
2. 该常规方法不适用于 **n为基数** 的情况：
	n为基数时中心剩余一个格子，但上一轮已经执行了 ***count+=1*** 
	导致 ***count\==n\*\*2*** ，从而跳出循环
	
	故：需要单独在循环结束时 ***if n%2\==1:*** ，手动打补丁***mat\[n//2]\[n//2]=count***

## 题解二
撞南墙法：
引入四面墙为边界，碰到墙先拐弯再移动墙
```Python
class Solution:  
    def generateMatrix(self, n: int) -> list[list[int]]:  
        count = 1  
        left, right=0, n - 1  
        top, button=0, n - 1  
        mat=[[0]*n for _ in range(n)]  
        while count<=n**2:  
            for j in range(left, right + 1):  
                mat[top][j]=count  
                count+=1  
            top+=1  
            for i in range(top, button + 1):  
                mat[i][right] = count  
                count+=1  
            right-=1  
            for j in range(right, left - 1, -1):  
                mat[button][j] = count  
                count+=1  
            button-=1  
            for i in range(button, top - 1, -1):  
                mat[i][left] = count  
                count+=1  
            left+=1  
        return mat
```
1. 每次循环完别忘**移动边界墙**，==🟠不能在循环内==执行
	注意：
	1. 边界取完情况：right、button要+1
	2. 边界越界情况：==left、top要-1==
	
2. 该方法可适用基数情况：注意修改**while条件**，count为n\*\*2时不会越界