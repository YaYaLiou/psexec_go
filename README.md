# Introduction

​									[readme](README.md)|[中文文档](./readme_zh.md).

This project provides a Go-based implementation of PsExec, using the native service program PSEXESVC.exe as the server-side component to run commands remotely on Windows systems. It handles service deployment, remote process execution, and result retrieval in a way that is consistent with PsExec-style administration workflows.

I hardcoded the path of "psexesvc.exe" in "psexec",If you want the psexesvc.exe you can get it from psexec.go

**This project is solely for educational purposes and cannot be utilized for any environmental infiltration**

## What can psexec.go do?

Use can you psexec to execute a command in remote computer or create a remote shell.

Just almost the same Microsoft's tool "psexec",we just use official server-side component PSEXESVC.EXE,the component have Microsoft's signature,so that may be overlooked by antivirus software.

## How to use?

- build the psexec_go:

  `go mod init psexec_go`

  `go mod tidy`

  `go build psexec.go`

- Use psexec_go execute command:

  `psexec_go.exe -user DOMAIN\\admin -host 192.168.1.10:445 -passwd xxx -cmd "whoami"`

- Use psexec_go create a remote shell:

  `psexec_go.exe -user DOMAIN\\admin -host 192.168.1.10:445 -passwd xxx -cmd "cmd"`

