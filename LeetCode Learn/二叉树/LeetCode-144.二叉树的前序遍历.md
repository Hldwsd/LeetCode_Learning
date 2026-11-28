---
aliases:
  - LeetCode-144
tags:
  - 二叉树
  - 树
  - 栈
difficulty: 1
日期: 2026-11-13
---
# 题目
## 描述
[LeetCode-144.二叉树的前序遍历](https://leetcode.cn/problems/binary-tree-preorder-traversal/description/)

给你二叉树的根节点 `root` ，返回它节点值的 **前序** 遍历。

## 示例

**示例 1：**
	**输入：** `root = [1,null,2,3]`
	**输出：** `[1,2,3]`
	**解释：**
	![](https://assets.leetcode.com/uploads/2024/08/29/screenshot-2024-08-29-202743.png)

**示例 2：**
	**输入：** `root = [1,2,3,4,5,null,8,null,null,6,7,9]`
	**输出：** `[1,2,4,5,6,7,3,8,9]`
	**解释：**
	![](https://assets.leetcode.com/uploads/2024/08/29/tree_2.png)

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
    def preorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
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
    def preorderTraversal(self, root: Optional[TreeNode]) -> List[int]:  
        my_list=[]  
        def tarversal(head):  
            if not head:  
                return
            # 中  
            my_list.append(head.val)  
            # 左
            tarversal(head.left)  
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
    def preorderTraversal(self, root: Optional[TreeNode]) -> List[int]:  
	    # 非空判断
        if not root:  
            return []  
        my_list=[]  
        stack=[root]  
        while stack:  
            head=stack.pop()  
            my_list.append(head.val)  
            if head.right:  
                stack.append(head.right)  
            if head.left:  
                stack.append(head.left)  
        return my_list
```

1. 注意：开头要进行 **非空判断**
2. 创建 `stack` 时，直接把 `root` 填入——减少后续肯细节操作
3. 栈为 *先进后出*，所以要先把 `head.right` 压栈，再把 `head.left` 压栈