## 轻松入手

### 🖥️ 环境准备


### 🎈 运行“A+B”问题

1. **运行一次简单的评测**

    ```
    $ go run main.go run --config ./data/problems/APlusB/problem.json ./data/codes/APlusB/ac.c
    ```

    *`./data/codes/APlusB`目录下提供了各种情况的测试代码，你可以测试判题机的工作状态和判题的准确性。*

    *\*默认的数据工作目录以配置文件所在的目录为准，本例中`./data/codes/APlusB`会被视作工作目录。配置中的文件名均为相对路径，如`0.in`会被解析成`./data/codes/APlusB/0.in`；`../0.in`会被解析成`./data/codes/0.in`等。*
    
    *\**最终所有文件路径都会被解析成绝对路径，故特判程序收到的运行参数中所有地址均为绝对路径的地址*

2. **运行评测并持久化到文件**

    ```
    $ go run main.go run --config ./data/problems/APlusB/problem.json --persistence ./result ./data/codes/APlusB/ac.c
    ```

3. **运行评测并持久化到文件（带签名和数字校验）**

    ```
    $ go run main.go run --config ./data/problems/APlusB/problem.json --persistence ./result --sign --key YOUR_GPG_KEY_FILE ./data/codes/APlusB/ac.c
    ```

    *\*此步骤会在控制台提示GPG密钥文件保护密码(passpharse)，你可以通过--passphrase参数直接传入，但不建议。*

### 📦 构建“A+B问题”的数据包

```
$ go run main.go pack --sign --key YOUR_GPG_KEY_FILE ./data/problems/APlusB/problem.json ./a+b.problem 
```
*\*此步骤会在控制台提示GPG密钥文件保护密码(passpharse)*

*\**如果不需要对数据包进行签名，去掉--sign参数和--key参数即可，程序默认会给数据包做简单的SHA-256校验*

### ⛳ 通过“A+B问题”的数据包，运行评测

```
$ go run main.go run --config ./a+b.problem ./data/codes/APlusB/ac.c
或者
$ go run main.go run --config ./a+b.problem --work-dir /tmp/a+b ./data/codes/APlusB/ac.c
```
运行评测时，--config参数支持识别是否为题目数据包文件。通过--work-dir参数设定数据包释放的工作目录，目录下相同的内容将被覆盖；如果不设置，默认使用`/tmp/<uuid4()>`作为工作目录，并在工作完成后删除该目录。

*\*此功能的设计初衷是希望用户能够更轻松通过CLI运行判题，题目数据包可以由OJ按照对应的格式导出，便于分发。*

*\**如果将判题机用于OJ，则不建议使用数据包的方式运行题目，因为同一个题目重复的解包过程会带来更多资源开销。建议OJ自己管理题目数据(类似`./data/problems`目录一样)，然后通过problem.json*

### 💡  Testlib判题

1. 编辑配置文件（参考`./data/problems/APlusB2/problem.json`)，启用testlib设置，配置generator、validator和checker等。
注意每个testcase的input、output都要命名！如果你想要生成

2. 使用`go run main.go problem build ./data/problems/APlusB2/problem.json`命令，编译构建对应的二进制程序。

    - (可选) 使用`go run main.go problem validate ./data/problems/APlusB2/problem.json`命令，运行validator对测试数据、
    手打数据(validator_cases)进行校验。其中，测试数据如果启用了generator，会运行generator生成数据，否则会使用Input文件中的数据。
    
    - (可选) 使用`go run main.go problem checker ./data/problems/APlusB2/problem.json`命令，运行checker对checker_cases的数据进行验证。
        
3. 使用`go run main.go problem generate ./data/problems/APlusB2/problem.json`命令，生成完整的评测数据输入文件。
如果带上`--with-answer`参数，则会运行答案代码，覆盖对应的输出文件。

4. 执行正常的判题命令即可。