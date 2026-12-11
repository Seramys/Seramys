### Seramys

独立开发者，正在把想法一个个做成产品。

**正在做**

- **DSHQ** — DeepSeek Harness 插件的体检中心与质量门禁。真实加载/卸载、effect 泄漏、HMR、版本矩阵、徽章与 CI 门禁，一条命令查完；v0.1.6 起带三层沙箱阶梯（Docker → WSL2 → best-effort 降级）。
- **dsh-glassbox** — DSH 输入框脱敏：手机号、身份证、银行卡、API Key、私钥与连接串本机识别，逐项确认、一键换成占位符、可撤销；零网络，只存掩码。
- **dsh-costacean** — DSH 的成本表：按模型计价，花费切到工作区/预设/模型/工具/来源/会话，缓存与峰谷单独算账，预算临界变色；纯本地。

码途漫漫，来日方长。

#### Selected work

| Project | What it does | Links |
|---|---|---|
| **DSHQ** | DSH 插件的质量与治理平台：能启动 ≠ 能卸载——真实加载/卸载、effect 泄漏、HMR、版本矩阵、沙箱隔离、质量注册表、企业策略与 CI 门槛；内置 DSH 侧边栏面板。 | [Repo](https://github.com/Seramys/dshq) · [npm](https://www.npmjs.com/package/@dshq/dsh-plugin) |

#### 最近

- **DSHQ v0.1.6**：沙箱阶梯落地，Docker / WSL2 / best-effort 自动降级；`dshq sandbox doctor` 查看当前机器命中哪一层。
- **DSHQ v0.1.5**：补齐宿主服务桩与动态 import 解析，真实插件不再被误判 broken。
