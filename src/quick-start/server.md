---
title: 服务器选择
order: 1
icon: server
date: 2025-05-28
---

::: info
本节讲述服务器购买，如果你已经拥有服务器，那么就直接进入下一节[部署安装](./install.md)
:::

## 服务器选择

1. 如果你想玩半纯净档，只有showme、5格装备栏等模组，其实2C2G5M(2个核心，2G内存，5Mbps带宽)的机器完全够用，当然要开启[虚拟内存(SWAP)](../faq/dmp/swap.md)。

::: tip
2C2G的机器未开启虚拟内存 ，可能会在部署阶段就出现卡死
:::

2. 如果你想多加几个大型模组，例如棱镜、勋章等，这些模组对服务器的性能就有所要求，一般推荐2C4G5M及以上的云服务器，并同时开启SWAP。

::: info
大型模组会有更多的CPU与内存消耗，且注意：
饥荒是单核游戏，一个世界使用一个CPU核心；例如地面和洞穴，就只使用2个核心，你的CPU核心再多也用不到
想要流畅的游戏体验，则需要高主频的CPU
:::

### 推广

#### 腾讯云

【腾讯云】云服务器、云数据库、COS、CDN、短信等云产品特惠热卖中，[查看详情](https://curl.qcloud.com/2hqqUCWI)

[![](assets/server/tencent-cloud.webp)](https://curl.qcloud.com/2hqqUCWI)

---

#### 星云工艺

[星云工艺 · NebulaCraft](https://www.nebulacraft.cn/games/dst?utm_source=dmp-readme&utm_medium=referral&utm_campaign=readme-ad)，饥荒联机版游戏云面板服。**不用自己部署 DMP**：开通后直接使用房间管理面板，多世界 / 创意工坊模组 / 每日备份全部标配，**¥14/月起**！ <sub>DMP 合作推广</sub>

- **机型分档**：E5-2680 v4 / Xeon 8272CL / Ryzen 9 7950X / 9950X 等，2 / 4 / 6 / 8 人档，预算优先或追求单核性能都能选
- **多世界开服**：森林 + 洞穴开箱即用，可加购扩到最多 6 个世界，海难、火山、猪镇自由搭配
- **模组与存档**：创意工坊模组一键启用（节点缓存加速）；ZIP 存档一键导入，配置 / 模组 / 地图一起迁移
- **运维与保障**：镇江 / 宁波 BGP 三线 · 不限制核心，不限制内存 · SLA 99.95% · 开通 24 小时内如有不满意无理由全额退款

**优惠码**：`DMPNEBULA`（首月6折） [点我立即开服](https://www.nebulacraft.cn/auth/register?aff=E288GU3C)

[![星云工艺](https://www.nebulacraft.cn/og-cover.jpg?v=20261026)](https://www.nebulacraft.cn/auth/register?aff=E288GU3C)

## 服务器购买

::: info
下方教程均以腾讯云为例，其他云服厂商的操作大同小异
:::

#### 镜像选择
注意购买过程中，服务器的镜像(系统)要选择 <code>Ubuntu 24.04 LTS</code> 及以上版本

![镜像选择](./assets/server/system.webp)

完成购买后，点击右上角的<strong>控制台</strong>，找到自己已购买的云服务器(轻量应用服务器)，点击登录，如果忘记了密码可以点击重置密码

![管理页面](./assets/server/dashboard.webp)

## 服务器登录
也可以直接免密登录，注意选择root用户(重要，后续的操作都需要使用root用户)

![登录](./assets/server/login.webp)

完成登录后，你将会看到如下界面，也意味着你完成了本节教程，可以进入下一节了

![终端](./assets/server/terminal.webp)
