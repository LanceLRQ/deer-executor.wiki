## 运行评测

### 帮助概览
```
NAME:
   main run - run code judging

USAGE:
   main run [command options] <config_file/problem_package> <code_file>

OPTIONS:
   --no-clean                                         Don't delete session directory after judge (default: false)
   --language value, -l value                         Code language name (default: "auto")
   --debug                                            Print debug log (default: false)
   --benchmark value                                  Start benchmark (default: 0)
   --persistence value, -p value                      Persistent judge result to file (support: gzip, none)
   --compress value                                   Persistent compressor type (default: "gzip")
   --sign, -s                                         Enable digital sign (GPG) (default: false)
   --detail                                           Show test-cases details (default: false)
   --gpg-key value, --key value                       GPG private key file
   --passphrase value, --password value, --pwd value  GPG private key passphrase
   --work-dir value, -w value                         Working dir, using to unpack problem package
   --session-id value                                 setup session id
   --session-root value                               setup session root dir
   --library value                                    library root for special judge, contains "testlib.h" and "bits/stdc++.h" etc. (default: "./lib")
   --help, -h                                         show help (default: false)

```