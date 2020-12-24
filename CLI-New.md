## 基于默认模板创建题目工程

```
NAME:
   Deer Executor - create a new problem with example

USAGE:
   deer-executor new [command options] <output_dir>

OPTIONS:
   --name value  template file name (found in ./lib/example/) (default: "a+b")
   --help, -h    show help (default: false)
```
### 参数列表

- `output_dir`   题目工程路径，如果目录不存在将被自动创建

### 选项参数说明

- `--name` 设定模板文件的名称，默认是`a+b`，这个文件位于`./lib/example/`下。
