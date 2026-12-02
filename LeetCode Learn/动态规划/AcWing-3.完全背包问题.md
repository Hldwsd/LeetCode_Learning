---
aliases:
  - AcWing-3
tags:
  - 动态规划
  - 背包问题
difficulty: 1
日期: 2026-12-01
---
# 题目
## 描述
[AcWing-3.完全背包问题](https://www.acwing.com/problem/content/3/)

有 N 种物品和一个容量是 V 的背包，每种物品都有**无限件可用**。

第 i 种物品的体积是 vi，价值是 wi。

求解将哪些物品装入背包，可使这些物品的总体积不超过背包容量，且总价值最大。  
输出最大价值。

#### 输入格式

第一行两个整数，N，V，用空格隔开，分别表示物品种数和背包容积。

接下来有 N 行，每行两个整数 vi,wi，用空格隔开，分别表示第 i 种物品的体积和价值。

#### 输出格式

输出一个整数，表示最大价值。

#### 数据范围

0<N,V≤1000  
0<vi,wi≤1000

## 示例
#### 输入样例

```
4 5
1 2
2 4
3 4
4 5
```

#### 输出样例：

```
10
```

- 注：此平台为ACM模式，需要 `input` 接收，自行处理成需要数据格式，`output` 输出到控制台

# 代码
## 题解一
 遍历物品选 1~k 次情况
	 不需要掌握~~( 会超时) ~~
```Python
from functools import cache  
# n物品数量,v背包容积  
bag = input().strip().split()  
N = int(bag[0])  
V = int(bag[1])  
  
volume = []     # 物品的体积  
worth = []     # 物品的价值  
for _ in range(N):  
    item = input().strip().split()  
    volume.append(int(item[0]))  
    worth.append(int(item[1]))  
  
@cache  
def f(i,capacity):  # 前i个物品中去选 背包容量为 capacity 最大价值  
    if i == 0:  
        return 0  
    max_value=0
    # 每轮取k个物品
    k=0
    # 遍历当前物品选 1~k 次情况
    while capacity-volume[i-1]*k>=0:
	    # 获取每轮价值的公式
        cur=f(i - 1, capacity - volume[i - 1] * k) + worth[i - 1] * k
        # 记录最大的价值
        max_value=max(max_value, cur)
        # 每轮 k+1 ,次数一轮比一轮多取一次
        k = k + 1  
    return max_value  
  
print(f(N, V))
```

## 题解二
### 朴素递归:
**选或不选:**
	选 会从当前位置开始，直到爆背包 (~~doge)~~
	直接提交会超时、超递归

```Python
from functools import cache  
  
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
volume = []  # 物品体积  
worth = []  # 物品价值  
for _ in range(n):  
    item = input().split()  
    volume.append(int(item[0]))  
    worth.append(int(item[1]))  
  
@cache  
# 前i个 -> 索引:0~i-1  
def f(i, capacity):  # 前i个物品中去选 背包容量为 capacity 最大价值  
    # base case 前0个物品 无价值  
    if i == 0:  
        return 0  
    # 判断是否可以选当前的物品, 选 会从当前位置i开始  
    if capacity - volume[i - 1] >= 0:  
        # 选  
        a = f(i, capacity - volume[i - 1]) + worth[i - 1]  
        # 不选  
        b = f(i-1, capacity)  
        return max(a, b)  
    else:  
        # 只能不选  
        return f(i-1, capacity)  
  
print(f(n, v))
```

### dp动态规划:

```Python
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
volume = []  # 物品体积  
worth = []  # 物品价值  
for _ in range(n):  
    item = input().split()  
    volume.append(int(item[0]))  
    worth.append(int(item[1]))  
  
dp = [[0] * (v + 1) for _ in range(n + 1)]  
  
for i in range(1, n + 1):  
    for capacity in range(1, v + 1):  
        if capacity - volume[i - 1] >= 0:  
            # 选  
            a = dp[i][capacity - volume[i - 1]] + worth[i - 1]  
            # 不选  
            b = dp[i - 1][capacity]  
            dp[i][capacity] = max(a, b)  
        else:  
            # 只能不选  
            dp[i][capacity] = dp[i - 1][capacity]  
  
print(dp[n][v])
```

### 滚动数组:

```Python
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
volume = []  # 物品体积  
worth = []  # 物品价值  
for _ in range(n):  
    item = input().split()  
    volume.append(int(item[0]))  
    worth.append(int(item[1]))  
  
dp = [0] * (v + 1)  
  
for i in range(n):  
    pre_dp = dp  
    for capacity in range(1, v + 1):  
        if capacity - volume[i - 1] >= 0:  
            # 选  
            a = pre_dp[capacity - volume[i - 1]] + worth[i - 1]  
            # 不选  
            b = pre_dp[capacity]  
            dp[capacity] = max(a, b)  
        else:  
            # 只能不选  
            dp[capacity] = pre_dp[capacity]  
  
print(dp[v])
```