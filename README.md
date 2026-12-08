### Seramys

独立开发者，正在把想法一个个做成产品。

**正在做**

- **Snapstrata** — Windows 的时间机器：整盘快照与单文件恢复。先建 VSS 卷影再读，被占用、正在写的文件照样进快照；blake3 内容寻址去重，相同内容只存一份；恢复前逐块校验，坏块不落盘；增量按 (大小, mtime 纳秒) 复用未变文件，日常备份秒级。
- **DSHQ** — DeepSeek Harness 插件的体检中心与质量门禁。真实加载/卸载、effect 泄漏、HMR、版本矩阵、徽章与 CI 门禁，一条命令查完；v0.1.6 起带三层沙箱阶梯（Docker → WSL2 → best-effort 降级）。

- **dsh-glassbox** — DSH 的玻璃盒：发送前把敏感信息逐项摊开——282 条本地规则、逐项确认、一键换成占位符、可撤销；自定义词典、隐私回执，以及按轮次分行的数据流图。零网络，只存掩码。

- **dsh-costacean** — DSH 的成本表：按模型计价，花费切到工作区/预设/模型/工具/来源/会话，缓存与峰谷单独算账，预算临界变色；纯本地。

码途漫漫，来日方长。

#### Selected work

| Project | What it does | Links |
|---|---|---|
| **Snapstrata** | Windows 的时间机器：VSS 卷影复制读被锁定的文件；FastCDC 内容寻址去重 + BLAKE3；XChaCha20-Poly1305 加密；增量扫描；扇区级系统镜像与可启动 VHDX；自绘安装器与自动更新。 | [Repo](https://github.com/Seramys/snapstrata) · [Release](https://github.com/Seramys/snapstrata/releases) |
| **DSHQ** | DSH 插件的质量与治理平台：能启动 ≠ 能卸载——真实加载/卸载、effect 泄漏、HMR、版本矩阵、沙箱隔离、质量注册表、企业策略与 CI 门槛；内置 DSH 侧边栏面板。 | [Repo](https://github.com/Seramys/dshq) · [npm](https://www.npmjs.com/package/@dshq/dsh-plugin) |
| **dsh-glassbox** | DSH 的玻璃盒：发送前把敏感信息逐项摊开——282 条规则（含 221 条 gitleaks 厂商签名）本地识别手机号、身份证、银行卡、邮箱、API Key、私钥与连接串，一键换成占位符、可撤销；自定义词典、隐私回执，以及一张按轮次分行的数据流图，看清内容流经了哪些工具与模型。零网络，只存掩码。 | [Repo](https://github.com/Seramys/dsh-glassbox) · [npm](https://www.npmjs.com/package/dsh-glassbox) |
| **dsh-costacean** | DSH 的成本表：按模型计价，花费切到工作区/预设/模型/工具/来源/会话，缓存与峰谷单独算账，预算临界变色；纯本地。 | [Repo](https://github.com/Seramys/dsh-costacean) · [npm](https://www.npmjs.com/package/dsh-costacean) |

#### 最近

> 每个产品只列最新一条动态。

- **Snapstrata v0.2.0**：增量补齐到三层——NTFS 文件索引 + USN 变更日志，原地改写又还原时间戳的改动也能抓到；GC 改为引用计数；压缩级别、线程、pack 大小按本机实测性能定档；新增裸机恢复、密钥轮换、备份范围白名单；自更新链路跑通——检查、下载、安装、自动重启，版本号编译时嵌入。
- **DSHQ v2.1.3**：更新交互打磨——进度条走完显示「正在重启插件…」，更新完成按钮立即消失、不再需要手动刷新。
- **dsh-glassbox v0.3.13**：修复桌面端数据流与记录页始终为空——桌面应用经 `dsh-app://` 代理的请求被同源围栏误判为跨站，现认作 shell 转发形态；数据流改为显示会话标题并落盘持久化，另加反馈页、自绘下拉与全套卡片化 UI。
- **dsh-costacean v0.1.6**：修复桌面端面板完全不可用——DSH 0.3 把认证拆到独立插件后，二次求证被当成拒绝导致所有路由 403；路由准入改为只认自己的 Host/Origin/回环 fence。
