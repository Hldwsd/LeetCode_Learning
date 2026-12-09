---
aliases:
  - LeetCode-207
tags:
  - 图论搜索
  - 拓扑排序
difficulty: 2
日期: 2026-11-23
---
# 题目
## 描述
[LeetCode-207.课程表](https://leetcode.cn/problems/course-schedule/description/)

你这个学期必须选修 `numCourses` 门课程，记为 `0` 到 `numCourses - 1` 。

在选修某些课程之前需要一些先修课程。 先修课程按数组 `prerequisites` 给出，其中 `prerequisites[i] = [ai, bi]` ，表示如果要学习课程 `ai` 则 **必须** 先学习课程  `bi` 。

- 例如，先修课程对 `[0, 1]` 表示：想要学习课程 `0` ，你需要先完成课程 `1` 。

请你判断是否可能完成所有课程的学习？如果可以，返回 `true` ；否则，返回 `false` 。

## 示例

**示例 1：**
	**输入：** `numCourses = 2, prerequisites = [[1,0]]`
	**输出：** `true`
	**解释：** `总共有 2 门课程。学习课程 1 之前，你需要完成课程 0 。这是可能的。`

**示例 2：**
	**输入：** `numCourses = 2, prerequisites = [[1,0],[0,1]]`
	**输出：** `false`
	**解释：** `总共有 2 门课程。学习课程 1 之前，你需要先完成​课程 0 ；并且学习课程 0 之前，你还应先完成课程 1 。这是不可能的。`

```Python
class Solution:  
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
```

# 代码
## 题解
图：
	转化成图，判断是否成环：循环除去 没有依赖 (被箭头指) 的节点，最后为空 则无环
```Python
from collections import deque  
  
class Solution:  
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:  
        indegree = [0 for _ in range(numCourses)]
        graph = [[] for _ in range(numCourses)]
		
        # a -> b
        for b, a in prerequisites:  
            graph[a].append(b)  
            indegree[b] += 1
		
        queue = deque()
        for i in range(numCourses):
            if indegree[i] == 0:
                queue.append(i)
  
        while queue:  
            cur_class = queue.popleft()  
            for after in graph[cur_class]:  
                indegree[after] -= 1
                if indegree[after] == 0:  
                    queue.append(after)  
			
        for item in indegree:
            if item != 0:
                return False
        return True
```

1. 前置条件：
	1. 入度表 indegree ：按序列存入——指向该序列 **节点个数** (被指向的个数)
	2. 邻接表 graph ：按序列存入——该序列所指向 **节点的序列**
2. 遍历 `prerequisites` 存入 `indegree graph` ，转化成图
3. 遍历 `indegree` 开始拆节点 `(a ->)`，若没有 环 则可以拆到 `0`