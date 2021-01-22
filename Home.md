<h1 align="center">Deer Executor</h1>
<p align="center">一个基于Go语言实现的代码评测工具</p>

简体中文 | ~~[English(in progress)](./Home.md)~~

## ✨ 特性
 - 以CLI方式运行，不需要OJ平台；
 - 支持多种编程语言程序的判定，你可以自行扩展更多的语言；
 - 支持将题目配置和数据打包，随处都能一行命令运行评测；
 - 支持评测结果压缩打包，便于OJ存档和回放；
 - 支持使用Testlib作为出题工具；
 - 基于Linux和Mac OS平台。

## ⚙️ 安装和编译

**开箱即用：**

```bash
$ go get github.com/LanceLRQ/deer-executor
$ deer-executor
```

此时，因为没有`lib`文件夹，部分功能可能无法使用。可以访问Releases页面下载编译好的二进制包。

**二次开发：**

请先确定当前环境为Linux或Mac OS环境，并且安装好`golang(1.13+)`、`gcc`和`g++`。假设当前用户目录为`/Users/lancelrq/github`

```bash
$ cd ~/github
$ git clone https://github.com/LanceLRQ/deer-executor.git
$ cd deer-executor
$ go get
$ go run main.go
```
`deer-common`依赖用于存放一些公共的定义和工具函数。如果需要修改，请先从[github](github.com/LanceLRQ/deer-common)把它克隆下来，然后做软链接到`./pkg`下

```bash
$ cd ~/github
$ git clone git@github.com:LanceLRQ/deer-common.git
$ ln -s ~/github/deer-common ~/github/deer-executor/pkg/deer-common
```

然后在`go.mod`文件里增加替换指令`replace github.com/LanceLRQ/deer-common@版本 => ./pkg/deer-common`。注意`版本`二字需要替换成当前`go.mod`文件内描述的版本，然后再返回deer-executor目录下运行或者编译程序吧。

