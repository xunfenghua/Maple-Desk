# 枫落书桌 / Maple Desk

> A cross-device focus learning space for students and self-disciplined learners.

枫落书桌（Maple Desk）是一个面向大学生、考研党、考公党、自律学习人群的 **跨设备专注学习与协同空间**。

它不是一个普通的番茄钟，而是一个围绕 **注意力管理** 设计的学习产品，核心目标是让手机、平板、PC 等设备从分心源变成专注工具，帮助用户在学习过程中实现：

- 一键进入专注状态
- 学习内容跨设备接力
- 双人 / 多人自习室协同
- 每日 / 每周专注复盘
- 基础注意力分析与中断记录

---

## 项目定位

枫落书桌希望解决的不只是“计时”问题，而是学习过程中更真实的几个问题：

1. 专注工具只管时间，不管环境
2. 多设备使用割裂，学习无法自然接力
3. 异地搭子 / 情侣 / 学习小组缺少低打扰协同方式
4. 用户不知道自己被什么打断，也缺少复盘依据

因此，本项目的核心方向是：

- **专注会话**
- **学习进度同步**
- **分布式自习室**
- **学习复盘与报表**
- **跨设备协同体验**

---

## 当前阶段

当前仓库目标是：

**先完成 Android MVP 最小闭环。**

第一阶段功能范围：

- 登录与设备绑定
- 专注会话
- 学习进度同步
- 双人自习室
- 基础报表

当前仓库定位不是“全部完成版”，而是：

- 第一批可开发
- 第一批可演示
- 第一批可继续接力扩展的工程基础版

---

## MVP 开发顺序

### 本周优先
1. 后端接口跑通
2. Android 核心页面跑通
3. PostgreSQL 表结构稳定
4. Android 连通 REST API

### 第二步再做
1. WebSocket 实时同步
2. Room 本地缓存
3. WorkManager 重试与离线补发
4. Android 平板适配
5. PC Companion 托盘端

---

## 技术方向

### Android
- Kotlin
- Jetpack Compose
- MVVM / MVI
- Hilt
- Room
- DataStore
- Retrofit + OkHttp

### Backend
- PostgreSQL
- REST API
- WebSocket（后续阶段接入）

### Push
- MVP 优先考虑 Firebase Cloud Messaging（FCM）

---

## 目标平台

当前优先级：

- Android 手机
- Android 平板
- 后端服务

后续扩展：

- PC Companion
- HarmonyOS
- Web 管理后台

---

## 核心页面

当前产品主链路页面包括：

- 首页 Dashboard
- 开始专注前设置页
- 专注中页面
- 单轮完成 / 休息过渡页
- 自习室列表页
- 自习室详情页
- 今日复盘页
- 周复盘页
- 设备管理页
- 我的页
- 学习接力 Workbench
- PC Companion 桌面协同页

---

## 项目特色

### 1. 跨设备专注
用户开启专注后，不只是开始倒计时，而是进入一个统一的专注会话状态。

### 2. 学习接力
用户可以在手机、平板、PC 之间接力学习内容，恢复进度、阅读锚点和上下文。

### 3. 分布式自习室
用户可以和搭子或学习小组一起进入自习室，看到彼此状态、轻量互动、完成打卡。

### 4. 专注复盘
系统会记录专注时长、中断次数、黄金专注时间段和基础行为分析，帮助用户优化学习习惯。

---

## 目录建议

```text
maple-desk/
├─ android-app/
├─ backend/
├─ docs/
├─ design/
├─ scripts/
└─ README.md
