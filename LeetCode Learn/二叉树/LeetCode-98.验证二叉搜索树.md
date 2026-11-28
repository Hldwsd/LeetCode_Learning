---
aliases:
  - LeetCode-98
tags:
  - 二叉树
  - 树
difficulty: 2
日期: 2026-11-16
---
# 题目
## 描述
[LeetCode-98.验证二叉搜索树](https://leetcode.cn/problems/validate-binary-search-tree/description/)

给你一个二叉树的根节点 `root` ，判断其是否是一个有效的二叉搜索树。

**有效** 二叉搜索树定义如下：

- 节点的左子树只包含 **严格小于** 当前节点的数。
- 节点的右子树只包含 **严格大于** 当前节点的数。
- 所有左子树和右子树自身必须也是二叉搜索树。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/12/01/tree1.jpg)
	**输入：** `root = [2,1,3]`
	**输出：** `true`

**示例 2：**
	![](https://assets.leetcode.com/uploads/2020/12/01/tree2.jpg)
	**输入：** `root = [5,1,4,null,null,3,6]`
	**输出：** `false`
	**解释：** `根节点的值是 5 ，但是右子节点的值是 4 。`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def isValidBST(self, root: TreeNode | None) -> bool:
```

# 代码
## 题解一
递归传递上下界 **(左右中)** ：
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def isValidBST(self, root: TreeNode | None) -> bool:  
        def dfs(node, item_min, item_max):  
	        # 判断空节点
            if not node:  
                return True  
            # 递归传上下界
            left_result = dfs(node.left, item_min, node.val)  
            right_result = dfs(node.right, node.val, item_max)  
			
            if left_result and right_result and item_min < node.val < item_max:  
                return True  
            return False  
        return dfs(root, float('-inf'), float('inf'))
```

1. 本题主要靠递归传递上下界：
	- 左节点范围：最小值~父节点值
	- 右节点范围：父节点值~最大值
	- 孙子节点还可根据上一个节点范围，继承范围继续缩减其范围
2. 判断返回条件：
	1. 先判断左右节点是否 `False` ，有则 `False`
	2. 再判断本节点值 `item_min < node.val < item_max`

### 优化
**剪枝** 提前判断条件 **(中左右)** ：
	不符合直接截断返回，不继续递归传值

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def isValidBST(self, root: TreeNode | None) -> bool:  
        def dfs(node, item_min, item_max):  
            if not node:  
                return True  
  
            if not item_min < node.val < item_max:  
                return False  
  
            left_result = dfs(node.left, item_min, node.val)  
            if not left_result:  
                return False  
  
            right_result = dfs(node.right, node.val, item_max)  
            if not right_result:  
                return False  
  
            return True  
        return dfs(root, float('-inf'), float('inf'))
```

## 题解二
二叉搜索树的**中序遍历**——有序递增 **(左中右)** ：
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def isValidBST(self, root: TreeNode | None) -> bool:  
        # 定义无限小的值，便于递归比较
        num = float('-inf')  
		  
        def inorder(node):  
            if not node:  
                return True  
			# 允许在内部函数中 修改外部函数 的 变量
            nonlocal num
            # 左
            left_result = inorder(node.left)
            # 中
            if node.val <= num:  
                return False
            # 赋下一轮比较值  
            num = node.val  
			# 右
            right_result = inorder(node.right)  
            return left_result and right_result  
		  
        return inorder(root)
```

- 外部定义一个无限小，便于递归比较
- 修改外部变量时:
	需要加 `nonlocal num` 
	允许在内部函数中 修改外部函数 的 变量

### 优化
**剪枝** ：
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, val=0, left=None, right=None):  
#         self.val = val  
#         self.left = left  
#         self.right = right  
class Solution:  
    def isValidBST(self, root: TreeNode | None) -> bool:  
        num = float('-inf')  
		
        def inorder(node):  
            if not node:  
                return True  
			
            nonlocal num  
            left_result = inorder(node.left)  
            if not left_result:  
                return False  
			
            if node.val <= num:  
                return False  
            num = node.val  
			
            right_result = inorder(node.right)  
            if not right_result:  
                return False  
			
            return True  
        return inorder(root)
```