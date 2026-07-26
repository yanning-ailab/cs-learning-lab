# Java

[← Back to Topic Map](../../../README.md)

## 1. Goal

建立足以阅读、运行和修改普通 Java 项目的知识框架。Java 当前不是第一优先级，先理解体系，项目真正需要时再深入 Spring 生态。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Runtime Model</strong></summary>

- JDK、JRE 与 JVM
- Source Code（源代码）、Bytecode（字节码）
- Compile（编译）与 Run（运行）
- Java 版本与兼容性
- Classpath（类路径）

</details>

<details>
<summary><strong>Level 2 · Language Fundamentals</strong></summary>

- Variable、Primitive Type 与 Reference Type
- Operator、Condition 与 Loop
- Method、Parameter 与 Return
- Array 与 String
- Package 与 Access Modifier（访问修饰符）

</details>

<details>
<summary><strong>Level 3 · Object-oriented Programming</strong></summary>

- Class 与 Object
- Encapsulation（封装）
- Inheritance（继承）
- Polymorphism（多态）
- Interface 与 Abstract Class（抽象类）
- Composition（组合）

</details>

<details>
<summary><strong>Level 4 · Core Libraries</strong></summary>

- Collections：List、Set、Map、Queue
- Generics（泛型）
- Exception（异常）
- File I/O
- Date and Time
- Stream API

</details>

<details>
<summary><strong>Level 5 · Project Engineering</strong></summary>

- Maven 与 Gradle
- Dependency（依赖）
- Project Structure（项目结构）
- Configuration（配置）
- Logging 与 Testing
- JAR 与应用打包

</details>

<details>
<summary><strong>Level 6 · Concurrency</strong></summary>

- Thread 与 Runnable
- Executor 与 Thread Pool（线程池）
- Synchronization（同步）
- Future 与异步任务
- Concurrent Collections

</details>

<details>
<summary><strong>Level 7 · Web Applications</strong></summary>

- HTTP Server
- Spring 与 Spring Boot 基础
- REST API
- Database 与 ORM（对象关系映射）
- Authentication 与 Configuration

</details>

## 3. Notes

- Java 源代码经过编译形成字节码，再由 JVM 执行。
- Interface 主要描述能力与契约，Class 负责具体实现。
- Maven 和 Gradle 用于管理依赖、构建和测试流程。

## 4. Questions

- [ ] JVM 如何实现跨平台运行？
- [ ] Interface 与 Abstract Class 如何选择？
- [ ] Spring Boot 为普通 Java Web 项目解决了什么问题？

## 5. Mastery Checklist

- [ ] 能解释 JDK、JRE、JVM、编译和运行的关系
- [ ] 能阅读 Java 基础语法与面向对象代码
- [ ] 能正确使用常见 Collections
- [ ] 能理解异常、泛型和文件读写
- [ ] 能看懂 Maven 或 Gradle 项目
- [ ] 能运行并修改一个基础 Java 项目
- [ ] 需要时能够进入 Spring Boot 学习
