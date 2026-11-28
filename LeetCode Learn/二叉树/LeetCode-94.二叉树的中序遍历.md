---
aliases:
  - LeetCode-94
tags:
  - 二叉树
  - 树
  - 栈
difficulty: 1
日期: 2026-11-13
---
# 题目
## 描述
[LeetCode-94.二叉树的中序遍历](https://leetcode.cn/problems/binary-tree-inorder-traversal/description/)

给定一个二叉树的根节点 `root` ，返回 _它的 **中序** 遍历_ 。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/09/15/inorder_1.jpg)
	**输入：** `root = [1,null,2,3]`
	**输出：** `[1,3,2]`

**示例 2：**
	**输入：** `root = []`
	**输出：** `[]`

**示例 3：**
	**输入：** `root = [1]`
	**输出：** `[1]`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def inorderTraversal(self, root: TreeNode | None) -> list[int]:
```

# 代码
## 题解一
**系统栈——递归**
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def inorderTraversal(self, root: Optional[TreeNode]) -> List[int]:  
        my_list=[]  
        def tarversal(head):  
            if not head:  
                return
            # 左
            tarversal(head.left)  
            # 中  
            my_list.append(head.val) 
            # 右
            tarversal(head.right)  
            return  
        tarversal(root)  
        return my_list
```

递归结构：
	- 跳出条件
	- 执行操作
	- 调用递归

## 题解二
**显示栈——栈**
模拟 **系统栈** 的实现方式
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def inorderTraversal(self, root: TreeNode | None) -> list[int]:  
        result, stack=[], []  
        cur=root  
        while cur or stack:  
            while cur:  
                stack.append(cur)  
                cur=cur.left  
            cur=stack.pop()  
            result.append(cur.val)  
            cur=cur.right  
        return result
```