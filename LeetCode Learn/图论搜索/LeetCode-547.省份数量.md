---
aliases:
  - LeetCode-547
tags:
  - 图论搜索
  - 并查集
difficulty: 2
日期: 2026-11-24
---
# 题目
## 描述
[LeetCode-547.省份数量](https://leetcode.cn/problems/number-of-provinces/description/)

有 `n` 个城市，其中一些彼此相连，另一些没有相连。如果城市 `a` 与城市 `b` 直接相连，且城市 `b` 与城市 `c` 直接相连，那么城市 `a` 与城市 `c` 间接相连。

**省份** 是一组直接或间接相连的城市，组内不含其他没有相连的城市。

给你一个 `n x n` 的矩阵 `isConnected` ，其中 `isConnected[i][j] = 1` 表示第 `i` 个城市和第 `j` 个城市直接相连，而 `isConnected[i][j] = 0` 表示二者不直接相连。

返回矩阵中 **省份** 的数量。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/12/24/graph1.jpg)
	**输入：** `isConnected = [[1,1,0],[1,1,0],[0,0,1]]`
	**输出：** `2`

**示例 2：**
	![](https://assets.leetcode.com/uploads/2020/12/24/graph2.jpg)
	**输入：** `isConnected = [[1,0,0],[0,1,0],[0,0,1]]`
	**输出：** `3`

```Python
class Solution:  
    def findCircleNum(self, isConnected: List[List[int]]) -> int:
```

# 代码
## 题解一
**连通块标记法:**
	邻接矩阵 (isConnected) ——索引：对应省索引，内容：是否与每个省连通
	(1:连通，0:不连通)
	连通块 (visited) ——索引：对应省索引，内容：是否遍历到
	(True:遍历到，False:没遍历到)
```Python
class Solution:
    def findCircleNum(self, isConnected: list[list[int]]) -> int:  
        n = len(isConnected)  
        count = 0
        # 初始化连通块
        visited = [False for _ in range(n)]  
        def dfs(i):
	        # 标记遍历到的城市
            visited[i] = True  
            for j in range(n):  
                if not visited[j] and isConnected[i][j] == 1:  
                    dfs(j)
        for i in range(n):  
            if not visited[i]:  
                dfs(i)  
                count += 1  
        return count
```


## 题解二
**标签合并法 ~~( 初级 并查集 )~~ :**
	默认带上不同标签，属于同一类合并标签
```Python
class Solution:  
    def findCircleNum(self, isConnected: list[list[int]]) -> int:  
        n = len(isConnected)  
        count = n
        # 初始化标签: 一个城市一个标签
        tag = [i for i in range(n)]  
        for row in range(n):
            for column in range(row + 1, n):
                if isConnected[row][column] == 0:  
                    continue
                if tag[column] == tag[row]:  
                    continue
                keep, drop = tag[row], tag[column]  
                for k in range(n):  
                    if tag[k] == drop:  
                        tag[k] = keep  
                count -= 1  
        return count
```

## 题解三
**并查集:** 
对外提供三个方法
	1. 查找 `find(a)`: 找出集合 `a` 的代表
	2. 合并 `union(a,b)`: 把 `a` 所在集合所有元素 和 `b` 所在集合所有元素合并
	3. 查同 `is_same_set(a,b)`: `a` 与 `b`是否在同一个集合

并查集 初始 数据结构:
```mermaid
flowchart BT
	a[a] --> a[a]
	b[b] --> b[b]
	c[c] --> c[c]
	d[d] --> d[d]
	e[e] --> e[e]
```

方法实现:
1. 查找 `find(a)`: 顺着箭头往上找，遇到环(指向自己的箭头)停止
```mermaid
flowchart BT
	b[b] --> a[a]
	a[a] --> a[a]
	d[d] --> c[c]
	c[c] --> c[c]
	e[e] --> d[d]
```

2. 合并 `union(a,b)` : 
- **小挂大:** 把查找 `find()` 到 (小)头节点 挂在另一个 (大)头节点
```mermaid
flowchart BT
	b[b] --> a[a]
	a[a] --> c[c]
	d[d] --> c[c]
	c[c] --> c[c]
	e[e] --> d[d]
```

- **扁平化:** 边遍历 边把该节点指向上一个节点
```mermaid
flowchart BT
	b[b] --> c[c]
	a[a] --> c[c]
	d[d] --> c[c]
	c[c] --> c[c]
	e[e] --> c[c]
```

3. 查同 `issameset(a,b)` : 查找 `find()` 两个头节点是否相同

```Python
# 定义 并查集 类
class UnionFind():  
    def __init__(self, n):
	    # 定义: 指针节点(列表: 索引 代表该节点索引,值 代表该节点指向的节点)
        self.parent = list(range(n)) 
        # 计数器
        self.count = n  
	
	# 查找
    def find(self, cur):
	    # 若当前为根节点,直接返回 根节点
        if self.parent[cur] == cur:  
            return cur  
        root = self.find(self.parent[cur])
        # 边查找,边把子节点指向根节点: 加快寻找速度
        self.parent[cur] = root
        return root
	
	# 合并
    def union(self, a, b):
	    # 把两节点的 根节点 指向一方: 防止不是 根节点 造成的 连接错误
        root_a = self.find(a)
        root_b = self.find(b) 
        if root_a == root_b:  
            return
        self.parent[root_a] = root_b
        # 每次成功合并根节点——少了一种省会(少了一个类别)
        self.count -= 1
  
class Solution:
    def findCircleNum(self, isConnected: list[list[int]]) -> int:  
        n = len(isConnected)  
        uf = UnionFind(n)  
        for i in range(n):  
            for j in range(i + 1, n):
                if isConnected[i][j] == 1:
                    uf.union(i, j)
        return uf.count
```