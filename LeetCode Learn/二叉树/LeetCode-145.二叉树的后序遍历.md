---
aliases:
  - LeetCode-145.二叉树的后序遍历
tags:
  - 二叉树
  - 树
  - 栈
difficulty: 1
日期: 2026-11-13
---
# 题目
## 描述
[LeetCode-145.二叉树的后序遍历](https://leetcode.cn/problems/binary-tree-postorder-traversal/description/)

给你一棵二叉树的根节点 `root` ，返回其节点值的 **后序遍历** 。

## 示例

**示例 1：**
	**输入：** `root = [1,null,2,3]`
	**输出：** `[3,2,1]`
	**解释：**
	![](https://assets.leetcode.com/uploads/2024/08/29/screenshot-2024-08-29-202743.png)

**示例 2：**
	**输入：** `root = [1,2,3,4,5,null,8,null,null,6,7,9]`
	**输出：** `[4,6,7,5,2,9,8,3,1]`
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
    def postorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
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
            # 左
            tarversal(head.left)  
            # 右
            tarversal(head.right)  
            # 中  
            my_list.append(head.val) 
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
### 1. 直接按遍历写
```Python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def postorderTraversal(self, root: TreeNode | None) -> list[int]:
        result, stack = [], []
        cur = root
        last = None          # 上一个被"访问（加入 result）"的节点

        while cur or stack:
            while cur:
                stack.append(cur)   # 一路向左，节点入栈
                cur = cur.left

            node = stack[-1]        # 栈顶节点，先不弹出
            # 如果右子树存在且还没处理过，就转去处理右子树
            if node.right and node.right is not last:
                cur = node.right
            else:
                # 右子树为空，或右子树刚处理完，才能访问 node
                stack.pop()
                result.append(node.val)
                last = node

        return result
```

### 2. 反转"前序"
```Python
# Definition for a binary tree node.  # class TreeNode:  #     def __init__(self, val=0, left=None, right=None):  #         self.val = val  #         self.left = left  #         self.right = right  class Solution:    
    def postorderTraversal(self, root: Optional[TreeNode]) -> List[int]:    
        # 非空判断  
        if not root:    
            return []    
        my_list, stack=[], [root]    
        while stack:    
            head=stack.pop()    
            my_list.append(head.val)   
            if head.left:    
                stack.append(head.left)   
            if head.right:    
                stack.append(head.right)    
        return my_list[::-1]
```
1. 并非完整前序：
	进栈：(根)左右；出栈：(根)右左；反转链表：左右(根)
	而前序为：(根)右左；(根)左右