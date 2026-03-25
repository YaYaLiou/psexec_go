# 介绍

​									[README](README.md) | [中文文档](./readme_zh.md)

本项目提供了一个基于 Go 的 PsExec 实现，使用原生服务程序 `PSEXESVC.exe` 作为服务端组件，用于在 Windows 系统上远程运行命令。它按 PsExec 风格的管理流程完成服务部署、远程进程执行和结果回传。

我在 `psexec` 中硬编码了 `PSEXESVC.exe` 的路径；如果你需要 `PSEXESVC.exe`，可以从 `psexec.go` 中获取。

**本项目仅用于学习目的，不可用于任何环境渗透或攻击。**

## psexec.go 可以做什么？

你可以使用 psexec 在远程主机上执行命令，或者创建远程 shell。

它与微软的 `psexec` 工具基本一致；我们使用官方服务端组件 `PSEXESVC.EXE`。该组件带有微软签名，因此在某些场景下可能被杀毒软件忽略。

## 如何使用？

- 构建 psexec_go：

  `go mod init psexec_go`

  `go mod tidy`

  `go build psexec.go`

- 使用 psexec_go 执行命令：

  `psexec_go.exe -user DOMAIN\\admin -host 192.168.1.10:445 -passwd xxx -cmd "whoami"`

- 使用 psexec_go 创建远程 shell：

  `psexec_go.exe -user DOMAIN\\admin -host 192.168.1.10:445 -passwd xxx -cmd "cmd"`
