---
aliases: LeetCode-337
tags:
  - 动态规划
difficulty: 2
日期: 2026-12-03
---
# 题目
## 描述
[LeetCode-337.打家劫舍 III](https://leetcode.cn/problems/house-robber-iii/description/)

小偷又发现了一个新的可行窃的地区。这个地区只有一个入口，我们称之为 root 。

除了 root 之外，每栋房子有且只有一个“父“房子与之相连。一番侦察之后，聪明的小偷意识到“这个地方的所有房屋的排列类似于一棵二叉树”。 如果 两个直接相连的房子在同一天晚上被打劫 ，房屋将自动报警。

给定二叉树的 root 。返回 在不触动警报的情况下 ，小偷能够盗取的最高金额 。

## 示例

**示例 1：**
    ![](https://assets.leetcode.com/uploads/2021/03/10/rob1-tree.jpg)
	**输入:**  `root = [3,2,3,null,3,null,1]`
    **输出:**  `7 `
    **解释:**  `小偷一晚能够盗取的最高金额 3 + 3 + 1 = 7`

**示例 2：**
    ![](https://assets.leetcode.com/uploads/2021/03/10/rob2-tree.jpg)
	**输入:**  `root = [3,4,5,1,3,null,1]`
    **输出:**  `9`
    **解释:**  `小偷一晚能够盗取的最高金额 4 + 5 = 9`


```Python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: TreeNode | None) -> int:
```

# 代码
## 题解一:
### 朴素递归:
范围性定义:

```Python
from functools import cache
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: TreeNode | None) -> int:
        # 在 node 节点下 的 最高金额
        @cache
        def f(node):
            if not node:
                return 0
            # 不选
            skip = f(node.left) + f(node.right)
            count = node.val
            # 选
            if node.left:
                count += f(node.left.left) + f(node.left.right)
            if node.right:
                count += f(node.right.left) + f(node.right.right)
            return max(skip, count)
        return f(root)
```

## 题解二:
多状态定义:
    后续遍历

```Python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: TreeNode | None) -> int:
        # 在 node 节点下 不偷的最高金额 和 偷的最高金额
        def f(node):
            if not node:
                return 0,0
            
            skip_l, steal_l = f(node.left)
            skip_r, steal_r = f(node.right)
            # 不偷
            skip = max(skip_l, steal_l) + max(skip_r, steal_r)                                                                                    
            # 偷
            steal = skip_l + skip_r + node.val
            return skip, steal
        skip, steal = f(root)
        return max(skip, steal)
```