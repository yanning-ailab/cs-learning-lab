# Computer Networks

[← Back to Topic Map](../../../README.md)

## 1. Goal

掌握足以理解网页、API、部署与常见连接错误的网络知识。目标不是成为网络工程师，而是能解释数据如何传输，并能定位基础故障。

## 2. Knowledge Map

<details open>
<summary><strong>Level 1 · Network Model</strong></summary>

- 网络、Client（客户端）与 Server（服务器）
- Request（请求）与 Response（响应）
- Packet（数据包）
- OSI 模型与 TCP/IP 模型
- 局域网、互联网与路由

</details>

<details>
<summary><strong>Level 2 · Addressing and Routing</strong></summary>

- MAC Address、IP Address、IPv4 与 IPv6
- Subnet（子网）、Gateway（网关）、NAT（地址转换）
- Port（端口）
- Domain（域名）与 DNS（域名系统）
- Router（路由器）如何转发数据

</details>

<details>
<summary><strong>Level 3 · Transport Layer</strong></summary>

- TCP 与 UDP
- Connection（连接）与 Three-way Handshake（三次握手）
- Reliability（可靠性）、Latency（延迟）、Bandwidth（带宽）
- Timeout（超时）与 Retry（重试）

</details>

<details>
<summary><strong>Level 4 · Application Layer</strong></summary>

- HTTP 与 HTTPS
- URL 的组成
- HTTP Method、Header、Body 与 Status Code
- Cookie、Session 与 Token
- WebSocket
- REST API 的网络基础

</details>

<details>
<summary><strong>Level 5 · Security and Diagnosis</strong></summary>

- TLS 与 Certificate（证书）
- Authentication（身份验证）与 Authorization（权限验证）
- CORS（跨域资源共享）
- `ping`、`ipconfig`、`nslookup`、`traceroute`、`curl`
- Browser DevTools（浏览器开发者工具）中的 Network 面板

</details>

## 3. Notes

- DNS 把人类可读的域名转换为网络可以定位的 IP 地址。
- 端口用于区分同一台机器上的不同网络服务。
- HTTP 负责应用层通信规则，HTTPS 在其基础上增加加密与身份验证。

## 4. Questions

- [ ] 浏览器输入网址后，完整发生了什么？
- [ ] 为什么有时能 `ping` 通，却无法访问网页？
- [ ] CORS 为什么主要由浏览器限制？

## 5. Mastery Checklist

- [ ] 能解释 Client、Server、IP、Domain、DNS 与 Port
- [ ] 能说明 TCP 和 UDP 的主要区别
- [ ] 能读懂常见 HTTP 请求与状态码
- [ ] 能解释 Cookie、Session 与 Token 的基本作用
- [ ] 能使用 `curl` 和浏览器 Network 面板检查请求
- [ ] 能初步定位 DNS、端口、超时与证书问题
