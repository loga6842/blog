---
title: 單臂路由讓 VLAN 互通
date: 2026-12-08
tags:
  - 分類/路由
  - 分類/實作
  - 主題/VLAN
  - 主題/Inter-VLAN
  - 設備/Cisco
  - 設備/Packet-Tracer
description: 用一台路由器的子介面（Router-on-a-Stick）讓 VLAN 10 與 VLAN 20 互相通訊。
---

接續 [[VLAN 與 Trunk 實作]]：兩個 [[VLAN]] 已經隔開了，現在要讓它們「有控制地」互通。做法是單臂路由（Router-on-a-Stick）。

## 原理

路由器只用一條實體線接到交換器，這條線設成 [[Trunk]]。路由器在這個介面上開多個「子介面」，每個子介面負責一個 VLAN，並當作那個 VLAN 的預設閘道。

## 設定

```
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.192
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.10.65 255.255.255.192
```

每個子介面的 IP，就是該子網路的第一個可用位址（見 [[子網路切割入門]] 的表格）。

電腦端記得把預設閘道設成對應的子介面 IP。

## 驗證

- `show ip interface brief`：子介面都是 up/up
- `show ip route`：看得到兩個直連網段
- VLAN 10 的電腦 ping VLAN 20 的電腦 ✅

> [!warning] 踩到的坑
> 實體介面 g0/0 忘記 `no shutdown`，子介面全部是 down。子介面會跟著實體介面的狀態。

## 心得

這一篇把前面三篇的觀念全部串起來：第 2 層的 VLAN、第 3 層的 IP 與子網路，以及兩層之間的閘道。這時候才真的懂 [[OSI 模型]] 分層的意義。

## 相關文章
<!-- 由 LLM 維護，請勿手改 -->
- [[VLAN 與 Trunk 實作]]：本篇的前置實作
- [[子網路切割入門]]：閘道位址從這裡來
- [[OSI 與 TCP-IP 模型筆記]]：第 2 層與第 3 層的分工
