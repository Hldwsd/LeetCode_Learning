---
aliases:
  - LeetCode-236
tags:
  - 二叉树
  - 树
difficulty: 2
日期: 2026-11-14
---
# 题目
## 描述
[LeetCode-236.二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/description/)
~~难上加难(看视频都看不下去)~~

给定一个二叉树, 找到该树中两个指定节点的最近公共祖先。

[百度百科](https://baike.baidu.com/item/%E6%9C%80%E8%BF%91%E5%85%AC%E5%85%B1%E7%A5%96%E5%85%88/8918834?fr=aladdin)中最近公共祖先的定义为：“对于有根树 T 的两个节点 p、q，最近公共祖先表示为一个节点 x，满足 x 是 p、q 的祖先且 x 的深度尽可能大（**一个节点也可以是它自己的祖先**）。”

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2018/12/14/binarytree.png)
	**输入：** `root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1`
	**输出：** `3`
	**解释：** `节点 5 和节点 1 的最近公共祖先是节点 3 。`
	
**示例 2：**
	![](https://assets.leetcode.com/uploads/2018/12/14/binarytree.png)
	**输入：** `root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4`
	**输出：** `5`
	**解释：** `节点 5 和节点 4 的最近公共祖先是节点 5 。因为根据定义最近公共祖先节点可以为节点本身。`

**示例 3：**
	**输入：** `root = [1,2], p = 1, q = 2`
	**输出：** `1`

```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.left = None  
#         self.right = None  
  
class Solution:  
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':  
        def dfs(cur_node):
```

# 代码
## 题解
深度优先遍历：
```Python
# Definition for a binary tree node.  
# class TreeNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.left = None  
#         self.right = None  
  
class Solution:  
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':  
        def dfs(cur_node):
	        # 特殊返回 递归传参  
	        # 若当前节点为空，直接返回 False, False, None
            if cur_node is None: 
	            # 当前节点无P，当前节点无Q，子树中不能确定最近公共祖先为None
                return False, False, None
			
			# 调用、接收 递归传参
			# 左子树有P，左子树有Q，左子树中已经确定最近公共祖先的地址
            left_has_p, left_has_q, left_x = dfs(cur_node.left)
            # 右子树有P，右子树有Q，右子树中已经确定最近公共祖先的地址
            right_has_p, right_has_q, right_x = dfs(cur_node.right)  
			
			# 准备 递归传参
			# 当前节点有P 为 左子树有P / 右子树有P / 当前节点为P
            cur_has_p = left_has_p or right_has_p or cur_node == p
            # 当前节点有Q 为 左子树有Q / 右子树有Q / 当前节点为Q
            cur_has_q = left_has_q or right_has_q or cur_node == q
			  
			# 当前节点地址
            cur_x = None
            # 判断 左 / 右 子树中是否存在已经确定最近公共祖先的地址
            # 1. 其一是另一的祖先
            if left_x:  
                cur_x = left_x  
            elif right_x:  
                cur_x = right_x  
            # 2. 在不同的左右节点中
            elif cur_has_p and cur_has_q:
                cur_x = cur_node  
			
			# 一般返回 递归传参
			# 返回三元元组：当前是否有P，当前是否有Q，当前节点地址
            return cur_has_p, cur_has_q, cur_x  
			
		# _, _,:占位不需要其值，x:接收 return cur_x
        _, _, x = dfs(root)  
        return x
```

思路：
	遍历——从上到下(从外到内)进行
	递归——从内到外(从下到上)拆开
	遍历二叉树，靠递归返回值向上传值

1. 作此题先要了解 **最近公共祖先** 中 P、Q 包含哪几种情况：
	1. P 和 Q 在不同的左右节点中
		则需要两组 `left_has_p `,`right_has_q` / `left_has_q`,`right_has_p` 
		存储递归返回的值
		
	2. P 和 Q 其一是另一的祖先
		1. 则需要 给当前节点地址赋值条件 加上 `cur_node == p/q` 条件
			考虑当前节点可能为 P / Q 的情况
			
		2. 在 赋值当前 `cur_x` 时，需要额外判断 `if left_x:` 和 `elif right_x:`
			若在同一左子树，则只有 `left_x` 有值，`right_x` 无值
			同一右子树，反之

2. 定义当前节点返回的值
	1. `cur_has_p`：当前节点后是否有P
	2. `cur_has_q`：当前节点后是否有Q
	3. `cur_x` ：当前节点子树中已经确定最近公共祖先的地址

3. 确定答案的关键：
```Python
if left_x:  
	cur_x = left_x  
elif right_x:  
    cur_x = right_x  
elif cur_has_p and cur_has_q:
    cur_x = cur_node 
```
左右子树都没有提前找到 x，说明 `p` 和 `q` 要么分别位于当前节点的左右子树，要么其中一个是当前节点，另一个在子树中。此时当前节点就是它们最近的公共祖先。

	1. 如果左子树中已经找到了 x ，那么答案就在左子树中，直接上传 `left_x`
	2. 否则，如果右子树中已经找到了 x ，直接上传 `right_x`
	3. 否则，如果当前子树同时包含 `p` 和 `q`，那么当前节点 `cur_node` 就是 x

4. 返回  `_, _, x = dfs(root)`：`_` 占位，返回 `x`

