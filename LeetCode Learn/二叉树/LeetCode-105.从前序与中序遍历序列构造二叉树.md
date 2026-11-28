---
aliases:
  - LeetCode-105
tags:
  - 二叉树
  - 树
  - 分治
difficulty: 2
日期: 2026-11-16
---
# 题目
## 描述
[LeetCode-105.从前序与中序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

给定两个整数数组 `preorder` 和 `inorder` ，其中 `preorder` 是二叉树的**先序遍历**， `inorder` 是同一棵树的**中序遍历**，请构造二叉树并返回其根节点。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2021/02/19/tree.jpg)
	**输入******  `preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]`
	**输出:**  `[3,9,20,null,null,15,7]`

**示例 2：**
	**输入:**  `preorder = [-1], inorder = [-1]`
	**输出:**  `[-1]`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:
```

# 代码
## 题解
分治思想 + 递归：
	把列好已知的，等未知的已知
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:  
        # not preorder or not inorder  
        if not preorder:  
            return None  
        root = TreeNode(preorder[0])  
        cur = root  
        cur_index = inorder.index(cur.val)  
        cur.left = self.buildTree(preorder[1:cur_index+1], inorder[:cur_index])  
        cur.right = self.buildTree(preorder[cur_index+1:], inorder[cur_index+1:])  
        return root
```



### 优化

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:  
        hash_table = {key: value for value, key in enumerate(preorder)}   
			  
        def recursion(pre_left, pre_right, in_left, in_right):  
            if pre_left>pre_right:  
                return None  
			  
            root_val = preorder[pre_left]  
            root = TreeNode(root_val)  
            index = hash_table[root_val]  
            left_size = index - in_left  
			  
            root.left=recursion(pre_left+1,pre_left+left_size,in_left,index-1)  
            root.right=recursion(pre_left+left_size+1,pre_right,index+1,in_right)  
			  
            return root  
			  
        return recursion(0,len(preorder)-1,0,len(inorder)-1)
```