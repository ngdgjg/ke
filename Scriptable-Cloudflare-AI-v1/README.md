# 免费替代方案：Scriptable AI 文本助手

仓 App 当前版本的剪贴板与脚本功能需要 Pro（用户界面显示 $9.99 一次性买断）。本方案不调用仓的收费模块，而在独立的免费 Scriptable App 中运行四项 AI 功能，共用原 Cloudflare Workers AI API。

## 安装
1. 打开 [AI-Text.js](./AI-Text.js)，复制完整代码。
2. 打开 Scriptable，点 + 新建脚本，粘贴，取名「AI 文本助手」。
3. 点击运行，选「配置或更换 API」，输入原 Account ID 和 Token。Token 存入 Scriptable Keychain，不写入脚本或 GitHub。
4. 再运行，选美语翻译、英文纠错、中文润色或通用问答，输入非敏感测试文字，确认后会调用 AI。看完结果后点「复制结果」，回原应用粘贴。

## 快捷使用
- 快捷指令 App → + → 搜索 Scriptable 的 Run Script / 运行脚本动作 → 选择 AI 文本助手 → 打开运行时显示/在 App 中运行。可添加至主屏幕；也可在 iPhone 辅助功能中设置轻点背面启动该快捷指令。
- 若需要处理选中文字，可在 Scriptable 中打开该脚本的设置，启用 Share Sheet Inputs → Text。支持共享文本的 App 中选中文字 → 分享 → Scriptable → AI 文本助手。也可以在快捷指令中将明确输入的文字作为 Run Script 的参数。
- 脚本会显示待处理文字并要求确认；不会自动读取剪贴板或监听打字。由于独立于仓，无法提供仓 Pro 内原生工具栏按钮。需要手动粘贴结果。

注意：API 权限、免费额度和网络连接仍由 Cloudflare 决定，不保证无限免费。不要发送敏感工作信息，不要把 Token 截图或上传。原仓 V6 不受影响。已通过模拟交互测试，尚待 iPhone 实测。

官方文档：[Scriptable](https://scriptable.app/docs/) · [Cloudflare API](https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility/).
