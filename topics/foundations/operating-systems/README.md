# Operating Systems

[← Back to Topic Map](../../../README.md)

## 1. Goal

理解程序为什么能运行，以及路径、权限、进程、内存和环境问题从何而来。重点服务于日常开发与故障排查。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · System Model</strong></summary>

- Hardware（硬件）与 Software（软件）
- Kernel（内核）与 User Space（用户空间）
- System Call（系统调用）
- Windows、Linux 与 macOS 的核心差异
- Boot（启动）与系统服务

</details>

<details>
<summary><strong>Level 2 · Processes and Threads</strong></summary>

- Program（程序）与 Process（进程）
- Thread（线程）
- Scheduling（调度）
- Concurrency（并发）与 Parallelism（并行）
- Deadlock（死锁）基础

</details>

<details>
<summary><strong>Level 3 · Memory</strong></summary>

- Physical Memory（物理内存）与 Virtual Memory（虚拟内存）
- Stack（栈）与 Heap（堆）
- Paging（分页）、Cache（缓存）与 Swap（交换空间）
- Memory Leak（内存泄漏）

</details>

<details>
<summary><strong>Level 4 · File System</strong></summary>

- File、Directory 与 File System
- Absolute Path（绝对路径）与 Relative Path（相对路径）
- 文件权限、扩展名与编码
- Symbolic Link（符号链接）
- Windows 与 Unix 路径差异

</details>

<details>
<summary><strong>Level 5 · Developer Environment</strong></summary>

- Terminal（终端）、Shell（命令解释器）与命令行
- Standard Input、Standard Output 与 Error Output
- Environment Variables（环境变量）与 `PATH`
- Process Management、Service 与 Log（日志）
- Runtime（运行时）与本地开发环境

</details>

<details>
<summary><strong>Level 6 · Isolation</strong></summary>

- Virtual Machine（虚拟机）
- Container（容器）与 Docker 基础
- WSL（适用于 Linux 的 Windows 子系统）
- Sandbox（沙箱）
- 本机、虚拟机与容器的区别

</details>

## 3. Notes

- 程序是静态文件，进程是程序运行后的实例。
- `PATH` 决定终端到哪些目录寻找可执行命令。
- 环境变量常用于保存配置，但敏感值不应提交到公开仓库。

## 4. Questions

- [ ] 为什么同一条命令在 PowerShell 和 Bash 中写法不同？
- [ ] 进程退出后，它占用的内存如何回收？
- [ ] Docker 与虚拟机的核心区别是什么？

## 5. Mastery Checklist

- [ ] 能解释内核、进程、线程和内存的基本关系
- [ ] 能正确使用绝对路径与相对路径
- [ ] 能理解文件权限和环境变量问题
- [ ] 能使用终端查看、启动与停止进程
- [ ] 能定位基本的路径、权限与 `PATH` 错误
- [ ] 能区分本机、虚拟机、WSL、容器与沙箱
