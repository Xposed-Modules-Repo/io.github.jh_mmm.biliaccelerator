# Bilibili Accelerator for Android

**一个致力于改善哔哩哔哩客户端视频加载体验的 LSPosed 增强模块。**

本项目是 [realzza/bilibili-accelerator](https://github.com/realzza/bilibili-accelerator) 的非官方 Android 移植版。

你是否遇到过明明网速很快，但看 B 站视频时依然频频卡顿、一直在转圈缓冲的情况？这通常是因为 B 站为了节省成本，为你分配了一些质量不稳定的边缘节点（甚至是他人的个人宽带节点）来加载视频。
本模块通过在后台智能接管 B 站客户端的视频加载过程，将这些容易卡顿的低速节点无缝切换至**官方的高速 CDN 服务器**，从而让你告别视频缓冲的烦恼。同时，模块内置了直观的**实时数据看板**，加速效果一目了然。

---

## 核心特性

本模块基于现代 **LibXposed (API 101+)** 构建，在底层对视频流与直播流请求进行智能拦截、重定向与并发调度，全面保障播放体验：

* **PCDN 深度识别与调度源站还原**：智能阻断低质 P2P/PCDN 节点与非标端口，强制回退至官方优质骨干网；针对 `mountaintoys.cn` / `szbdyd.com` 等调度流，识别并提取 `xy_usource` 参数动态恢复原生官方 CDN，并在 Playinfo 备用地址列表中完备保全。
* **MCDN 调度策略颗粒度**：支持 `proxy-all`（默认推荐，通过云厂商官方 CDN 全量中继代理所有 MCDN 节点）与 `proxy-v1`（仅针对 `/v1/resource/` 资源接口走官方中继代理，常规中继流直连原节点以避免 UPOS 403 鉴权失败）双档位自适应调度。
* **Akamai 节点签名保护与全 Akamai 供体镜像合成（All-Akamai Donor Synthesis）**：自动识别海外与官方 Akamai 鉴权节点，默认保留专属 HMAC Token 签名安全放行（`akamai-pass`）。在开启重定向 Akamai 且全部候选节点皆为 Akamai（海外无普通官方镜像供体）的特殊场景下，智能允许以 Akamai 链接作为供体合成 UPOS 镜像并发池，配合熔断黑名单自动剔除 403 节点，海外用户亦可安全享受 BTR 多源分片加速。
* **BTR 多源并发分片加速（Bilibili Thread Ripper）**：
  * **自动动态线程调节（Auto Concurrency）与开播冲刺（Startup/Seek Sprint）**：开播与 Seek 冲刺阶段按梯级并发拉取，起播完成后平滑回落至基准并发；运行期仅在真实播放压力下结合滑动窗口吞吐收益评估动态升档，兼顾加载速度、功耗与防风控。
  * **动态对冲与慢节点实时救援（Early Hedge & Straggler Rescue）**：根据切片 EWMA 往返时延动态计算对冲延迟，监测首发请求实时速率与滴流中断，提前唤醒对冲线程抢拉，杜绝长尾慢分片转圈。
  * **自适应切片尺寸（Dynamic Chunk Size）**：在 256KB~2MB 间按视频体积与清晰度动态匹配分片大小，音频采用 128KB 极低时延切片与独立 2 线程隔离。
  * **自定义白名单 CDN 节点池**：支持增删多达 32 个白名单 CDN 镜像节点与 2~16 并发线程滑块调节。
  * **OkHttp HTTP/1.1 独立物理连接池并发**：显式采用 HTTP/1.1 独立物理连接池，突破单 TCP 连接限速并杜绝 HTTP/2 队头阻塞与 `RST_STREAM`/`GOAWAY` 异常。
  * **0KB 空响应包与截断熔断、403 自适应重试**：严格校验探测包与分片完整性，同步音视频双轨合法请求头并保留原生安全直连灾备链路。
  * **剧集加速专属模式（Episode Acceleration）**：针对番剧、电影、纪录片等 PGC 内容提供专属调度，自动隔离港澳台及海外版权镜像，安全放行试看片段（`is_preview`）与硬件 DRM 加密流。
  * **直播流多源并发加速（Live Concurrency Acceleration）**：支持 FLV 直播流多节点对冲竞速与 fMP4 HLS 切片解析预取，保留原始百分比编码与独立鉴权签名，过滤 PCDN/MCDN 保障直播秒开与低延迟。
* **点播智能自适应路由（Auto VOD Routing，非 BTR 模式）**：关闭 BTR 并发分片加速时自动启用，基于 Shaka 双半衰期 EWMA 追踪真实下行吞吐与播放器卡顿，自动执行 768KB 测速竞速并在满足增益阈值时平滑切源。
* **现代双风格界面与实时数据看板**：支持官方 **MIUIX** 与 **Material 3** 风格实时切换、莫奈动态取色（Material You）、自定义底栏样式、下拉刷新看板、实时拦截日志与分流染色。

---

## 安装与激活

### 前置要求

* 已 Root 的 Android 设备
* 已安装并激活支持现代 **LibXposed (API 101+)** 的 [LSPosed](https://github.com/LSPosed/LSPosed) 或 Vector 等框架
* 哔哩哔哩官方客户端（支持标准版 / 概念版 / 国际版 / HD 版等）

### 激活步骤

1. 下载最新版的 `BiliAccelerator-v2.0.0.apk` 并安装。
2. 打开你的框架管理器（如 **LSPosed Manager**），在“模块”列表中找到 **Bili Accelerator** 并勾选启用。
3. 在模块的作用域设置中，勾选你需要加速的 B 站客户端（如：`tv.danmaku.bili` / `com.bilibili.app.in` / `com.bstar.intl` 等）。
4. **强行停止**（杀掉后台）哔哩哔哩客户端。
5. 重新打开哔哩哔哩。
6. 打开本模块的 APP，若顶部状态显示 **“✅ 已激活”**，即代表配置成功。此时去 B 站随意播放一个视频，即可在面板中观察到拦截与重定向的计数正在增加。

---

## 遇到问题？

**Q1: 打开模块 APP 显示“未激活”怎么办？**

* 请检查框架管理器中是否已勾选启用本模块，并且**正确勾选了哔哩哔哩客户端作为作用域**。
* 每次更新模块或修改作用域后，必须**强行停止**（杀掉后台）哔哩哔哩客户端，然后重新打开才会生效。
* 如果确认操作无误但依然显示未激活，请尝试重启手机或重启框架服务。

**Q2: 播放视频时一直转圈缓冲，或者提示加载失败？**

* 可能是 B 站服务器临时调整了策略，或者你的网络运营商对重定向后的高速节点连接不佳。
* 部分极旧或最新的 B 站客户端版本可能会更改底层的播放机制。建议你在框架中暂时关闭本模块，排查是否为网络本身的问题。如果确认是模块导致，请在 Issue 中反馈你使用的 B 站版本号。

**Q3: 播放了视频，但面板里的拦截/重定向统计数据一直为 0？**

* 请先确认模块状态是否为“已激活”。
* 在非高峰时段或播放冷门视频时，B 站可能本身就为你分配了官方的优质 CDN，没有触发模块的拦截规则，此时计数不增加属于正常现象。
* 如果持续多天、播放任何视频都不增加，可能是 B 站客户端的更新导致模块的拦截机制失效，欢迎携带日志提交 Issues，并请关注后续更新。

---

## 反馈与问题提交

如果你在使用本模块时遇到了 Bug、闪退、或者有任何功能建议，请直接前往源码仓库 [jh-mmm/bilibili-accelerator-android 的 Issues](https://github.com/jh-mmm/bilibili-accelerator-android/issues) 页面提交，我会尽快处理。

---

## 鸣谢与开源协议

本项目基于 [MIT License](https://github.com/jh-mmm/bilibili-accelerator-android/blob/main/LICENSE) 许可协议开源。

* 特别感谢上游项目 [realzza/bilibili-accelerator](https://github.com/realzza/bilibili-accelerator) 的原作者。本 Android 模块的核心逻辑架构与拦截规则均参考自该项目！
* 特别感谢 [MrTangLuyao/Bilibili-thread-ripper (BTR)](https://github.com/MrTangLuyao/Bilibili-thread-ripper) 项目。本模块在业务层通过 URL Hook + 本地回环代理进行多线程 Range 分片并发拉取（BTR 调度加速）的核心思路参考自该项目！
