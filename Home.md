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

请先确定当前环境为Linux或Mac OS环境，并且安装好`golang(1.13+)`、`gcc`和`g++`
```
$ git clone https://github.com/LanceLRQ/deer-executor.git
$ cd deer-executor
$ go get
$ go run main.go
```
也可以访问本项目的Github Action下载编译好的二进制包（暂时只有Linux版本）。
