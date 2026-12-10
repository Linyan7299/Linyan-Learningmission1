# 工作日志5（2026-12-10）

## 一、工作小记

在 Ubuntu 环境下用 gcc 和 Makefile 完成了编译环境的验证。编写了 EnvCheck.c 和 Makefile，用 make 一键编译并运行，成功输出 Environmental Check Passed!!!，说明 gcc 和 make 配合正常，编译工具链完整。

## 二、工作计划

进行自我检验任务（htop 查看 CPU、apt 安装记录、提 PR 合并），放在 Step6。

## 三、运行示例

```bash
$ make
gcc -Wall -O2 EnvCheck.c -o hello

$ ./hello
Environmental Check Passed!!!
```
