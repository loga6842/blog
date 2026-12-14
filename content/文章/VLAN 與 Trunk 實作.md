---
title: VLAN 與 Trunk 實作
date: 2026-11-26
tags:
  - 分類/交換
  - 分類/實作
  - 主題/VLAN
  - 設備/Cisco
  - 設備/Packet-Tracer
description: 在 Packet Tracer 用兩台交換器建立 VLAN 10、20，並用 Trunk 串起來的實作紀錄。
---

這週的實作是用兩台 Cisco 2960 交換器，把業務部和行政部分到不同的 [[VLAN]]，兩台交換器之間用 [[Trunk]] 連接。

## 拓樸

- SW1、SW2 各接兩台電腦
- VLAN 10：業務部，`192.168.10.0/26`
- VLAN 20：行政部，`192.168.10.64/26`
- SW1 的 G0/1 接 SW2 的 G0/1，設成 Trunk

子網路是沿用 [[子網路切割入門]] 算出來的結果。

## 設定步驟

### 1. 建立 VLAN

```
SW1(config)# vlan 10
SW1(config-vlan)# name Sales
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name Admin
```

### 2. 把連接埠分進 VLAN

```
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

### 3. 設定 Trunk

```
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
```

SW2 做一樣的設定。

## 驗證

- `show vlan brief`：確認連接埠在對的 VLAN
- `show interfaces trunk`：確認 Trunk 有起來、允許的 VLAN 正確
- 同 VLAN 的電腦可以 ping 通，不同 VLAN 的 ping 不通 ✅（這是對的！）

> [!question] 卡住的地方
> 一開始 SW2 那邊的 VLAN 10 電腦 ping 不到 SW1 的。查了半天，原來 SW2 根本沒建立 VLAN 10，Trunk 雖然允許 10，但交換器自己沒有這個 VLAN。

不同 VLAN 要互通，就要進到第 3 層，下一篇 [[單臂路由讓 VLAN 互通]] 接著做。

## 相關文章
<!-- 由 LLM 維護，請勿手改 -->
- [[子網路切割入門]]：本篇使用的子網路規劃
- [[單臂路由讓 VLAN 互通]]：讓 VLAN 10 和 20 互通的下一步
- [[OSI 與 TCP-IP 模型筆記]]：VLAN 屬於第 2 層的觀念
