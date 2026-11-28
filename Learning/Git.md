
# 前提
## 基础文件命令
- Is/jl：查看当前目录
- cat：查看文件内容
- touch：创建文件
- vi：vi编辑器

## Git个人信息
git config --global user.name
git config --global user.email

## 创建别名
1. 打开用户目录,创建.bashrc文件
	部分windows系统不允许用户创建点号开头的文件,可以打开gitBash,执行
	`touch ~/.bashrc`
	
2. 2.在.bashrc文件中输入如下内容:
```Shell
#用于输出git提交日志
alias git-log='git log -- pretty=oneline -- all -- graph -- abbrev-commit'
#用于输出当前目录所有文件及基本信息
alias 11='ls -al'
```
3. 打开gitBash，执行 `source ~/.bashrc`

# Git操作
## 获取本地仓库
要使用Git对我们的代码进行版本控制,首先需要获得本地仓库

1. 创建一个空目录作为本地Git仓库
2. 进入目录，右键打开Git bash
3. 执行命令 `git init`
4. 创建成功后可看到.git目录

## 基础指令
Gi工作目录下对于文件的修改(增加、删除、更新)会存在几个状态
这些修改的状态会随着我们执行Git的命令而发生变化。
![[Git.png]]
本章节主要讲解如何使用命令来控制这些状态之间的转换:
1. `git add .`
	`.` 所有工作区文件到暂存区
	工作区-->暂存区
	
2. `git commit -m '注释'`
	暂存区-->本地仓库
	
3. `git status`
	查看修改的状态(status)
	
4. `git log`
	查看提交信息






# 问题解决
## 解决乱码
解决GitBash乱码问题：

1. 打开GitBash执行下面命令
```Shell
git config -- global core.quotepath false I
```

2. ${git_home}/etc/bash.bashrc 文件最后加入下面两行
```Shell
export LANG="zh_CN.UTF-8"
export LC_ALL="zh_CN.UTF-8"
```