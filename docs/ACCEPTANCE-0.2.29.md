# 0.2.29 验收

- 引擎、插件清单、锁文件及可选 Typert peer 统一为 `>=0.3.0-rc.5`。DSH 的版本判定使用 SemVer 的 `includePrerelease: true`，因此 rc.2、后续 RC 和稳定版都不会单纯因为原上限而被拒绝；rc.4 仍不满足最低版本。开放加载不等于验证所有未来版本。
- 插件运行时代码与 0.2.28 一致（client.js SHA-256: `fd5e112abc055b6d00f93ccfecfb464854e1d4ed45e4f69125390d2650f1da6a`）。新增版本声明一致性测试，59 项本地自动化测试通过。
- 0.2.28 的真实 Linux Web Host 测试已覆盖 DSH 0.3.0-rc.5 和 0.4.0-rc.1 的 UI、团队协作、31 次实际出站请求断言（DeepSeek Messages、Anthropic Messages、OpenAI Responses；本地模拟 API）。Ultra/Fast 开启、撤销、重开均验证，不证明实际供应商推理效果，也未消耗套餐。
- Windows Desktop 实机及未来宿主 API 的兼容性仍须验收。
