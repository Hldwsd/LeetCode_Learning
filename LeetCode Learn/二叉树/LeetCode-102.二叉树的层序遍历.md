---
aliases:
  - LeetCode-102
tags:
  - 二叉树
  - 树
  - BFS最短路径
difficulty: 2
日期: 2026-11-15
---
# 题目
## 描述
[LeetCode-102.二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/description/)

给你二叉树的根节点 `root` ，返回其节点值的 **层序遍历** 。 （即逐层地，从左到右访问所有节点）。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2021/02/19/tree1.jpg)
	**输入：** `root = [3,9,20,null,null,15,7]`
	**输出：** `[[3],[9,20],[15,7]]`

**示例 2：**
	**输入：** `root = [1]`
	**输出：** `[[1]]`

**示例 3：**
	**输入：** `root = []`
	**输出：** `[]`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:
```

# 代码
## 题解
使用队列：
	存储每层节点值
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:  
        if not root:  
            return []  
        # 创建队列
        queue = deque()  
        queue.append(root)  
        # 创建返回的列表
        my_list=[]  
        while queue:  
	        # 临时 存储每层 节点值 的列表
            cur_list=[]  
            # 每层弹出数量为 queue 长度
            for i in range(len(queue)): 
	            # 左弹出队列 
                cur = queue.popleft()  
                cur_list.append(cur.val)  
                if cur.left:  
                    queue.append(cur.left)  
                if cur.right:  
                    queue.append(cur.right)  
            my_list.append(cur_list)  
        return my_list
```

1. 队列可以存储遍历到的节点地址：当前：从左到右存储，下轮：从左到右取出
	- ==Python中队列定义：`queue = deque()`，取出： `queue.popleft()`==
2. 注意取出地址数量：每层弹出 *队列* 数量为 **queue 长度** 
3. 创建两列表：一个存返回列表，一个存每层的节点值