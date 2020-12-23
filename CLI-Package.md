## 打包题目数据

### 帮助概览
```
NAME:
   Deer Executor - problem package manager

USAGE:
   deer-executor package command [command options] [arguments...]

COMMANDS:
   build    build problem package
   unpack   unpack problem package
   info     show problem package info
   help, h  Shows a list of commands or help for one command

OPTIONS:
   --help, -h  show help (default: false)
```

### `build` 打包一个可以独立运行评测的题目包
---

```
NAME:
   Deer Executor - build problem package

USAGE:
   deer-executor package build [command options] configs_file output_file

OPTIONS:
   --sign, -s                                                   Enable digital sign (GPG) (default: false)
   --gpg-key value, --key value                                 GPG private key file
   --passphrase value, -p value, --password value, --pwd value  GPG private key passphrase
   --help, -h                                                   show help (default: false)
```
#### 参数列表

`configs_file`  题目的配置文件所在路径
`output_file`   题目包输出路径

#### 选项参数说明

- `--sign` 对试题包进行GPG签名    
- `--gpg-key <GPG私钥文件>` 设置GPG私钥文件的地址
- `--passphrase 密码` 通过参数告知GPG私钥的密码（如果你在命令行里操作，出于安全考虑建议不要使用这个参数）

### `unpack` 打包一个可以独立运行评测的题目包
---

```
NAME:
   Deer Executor - unpack problem package

USAGE:
   deer-executor package unpack [command options] package_file output_dir

OPTIONS:
   --no-validate  disable package validation (default: false)
   --help, -h     show help (default: false)
```
#### 参数列表

`package_file`  题目包文件所在路径
`output_dir`    题目包输出路径

#### 选项参数说明

- `--no-validate` 解包时不进行签名校验

### `info` 打包一个可以独立运行评测的题目包
---

```
NAME:
   Deer Executor - show problem package info

USAGE:
   deer-executor package info [command options] package_file

OPTIONS:
   --sign      output GPG signature info (default: false)
   --help, -h  show help (default: false)
```
#### 参数列表

`package_file`  题目包文件所在路径

#### 选项参数说明

- `--sign` 输出签名信息

