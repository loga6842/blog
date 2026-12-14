---
title: Trunk
tags:
  - 概念
  - 主題/VLAN
---
Trunk 是一條可以同時承載多個 [[VLAN]] 流量的連線。封包在 Trunk 上傳送時會加上 802.1Q 標籤，讓另一端知道它屬於哪個 VLAN。

## 重點
- 常用在交換器對交換器、交換器對路由器
- Cisco 指令：`switchport mode trunk`
- 可以用 `switchport trunk allowed vlan` 限制允許的 VLAN
- 兩端交換器都必須建立該 VLAN，流量才通得過

## 在這些文章出現過
- [[VLAN 與 Trunk 實作]]：SW1 與 SW2 之間的 Trunk
- [[單臂路由讓 VLAN 互通]]：路由器與交換器之間的 Trunk
