## 题目管理
```
NAME:
   Deer Executor - problem workdir manager

USAGE:
   deer-executor problem command [command options] [arguments...]

COMMANDS:
   build, b          compile binary source codes
   validate, v       run validator cases and test case input
   generate, gen, g  generate test case's input/output
   checker, c        run checker cases
   help, h           Shows a list of commands or help for one command

OPTIONS:
   --help, -h  show help (default: false)
```

### `build` 构建二进制程序
---

在本地调试题目的时候，如果涉及到使用特殊评测，必须通过这个命令去编译对应的特判程序代码。这个命令会根据题目配置信息，自动构建checker（包括交互）、validator和generator等程序并存储到 `<workdir>/bin`下。

顺便一提，这些二进制程序是适应当前操作系统环境编译的，故不会被打包到题目里。

```
NAME:
   Deer Executor - compile binary source codes

USAGE:
   Deer Executor problem build [command options] configs_file

OPTIONS:
   --library value, -l value  library root for special judge, contains "testlib.h" and "bits/stdc++.h" etc. (default: "./lib")
   --help, -h                 show help (default: false)
```
#### 参数列表

`configs_file`  题目的配置文件所在路径

#### 选项参数说明

- `--library` 设置编译时所需库文件的位置，默认当前程序所在位置下`./lib`目录。如果需要testlib支持请把testlib.h放到这个目录下。（`bits/stdc++.h`是为MacOS下能正确编译有这个引用的C++代码而设置的，你可以自行选择是否需要这个文件）
