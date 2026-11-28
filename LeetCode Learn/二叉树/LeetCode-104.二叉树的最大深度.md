---
aliases:
  - LeetCode-104
tags:
  - 二叉树
  - 树
difficulty: 1
日期: 2026-11-14
---
# 题目
## 描述
[LeetCode-104.二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/description/)

给定一个二叉树 `root` ，返回其最大深度。

二叉树的 **最大深度** 是指从根节点到最远叶子节点的最长路径上的节点数。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/11/26/tmp-tree.jpg)
	**输入：** `root = [3,9,20,null,null,15,7]`
	**输出：** `3`

**示例 2：**
	**输入：** `root = [1,null,2]`
	**输出：** `2`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def maxDepth(self, root: TreeNode | None) -> int:
```

# 代码
## 题解
后序遍历：
	左、右、操作(根)
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def maxDepth(self, root: TreeNode | None) -> int:  
        if not root:  
            return 0  
        return max(self.maxDepth(root.left),self.maxDepth(root.right))+1
```

1. 后序遍历进行递归，返回其深度：空节点 返回 `0` ，左右子节点 返回到父节点取大数 `+1`
2. 注意判断节点为空返回不要写成了 `not root.left / root.right` 应直接判断 `not root`