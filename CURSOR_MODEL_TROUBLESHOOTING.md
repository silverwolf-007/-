# Cursor 付费用户模型访问问题排查指南

## 问题描述
您是 Cursor Pro Plan 用户，但在模型列表中只能看到基础模型，缺少高级模型如：
- Claude 3.5 Sonnet
- Claude 3 Opus
- GPT-4 / GPT-4 Turbo
- Gemini Pro
等其他高级模型

## 当前可见模型
根据您的截图，当前只显示：
- Composer 1
- Grok Code
- DeepSeek R1
- DeepSeek V3.1
- Grok 4 / Grok 4 Fast
- Kimi K2

## 故障排查步骤

### 方法 1: 刷新模型列表
1. **点击刷新按钮**
   - 在模型列表右上角有一个刷新图标（圆形箭头）
   - 点击它来重新加载可用模型列表
   - 等待几秒钟让系统同步

2. **重启 Cursor**
   - 完全退出 Cursor 应用程序
   - 重新打开 Cursor
   - 检查模型列表是否更新

### 方法 2: 检查网络连接
1. **验证网络状态**
   - 确保您的网络连接正常
   - Cursor 需要联网来获取模型列表和订阅信息
   
2. **检查防火墙/代理设置**
   - 如果使用 VPN 或代理，尝试暂时关闭
   - 确保防火墙没有阻止 Cursor 的网络请求
   - 检查公司网络是否有限制

3. **测试特定域名连接**
   - Cursor 可能需要访问特定的 API 端点
   - 尝试访问: https://www.cursor.com
   - 检查是否有 DNS 解析问题

### 方法 3: 账户同步问题
1. **登出并重新登录**
   - 点击左上角的账户信息 (2779881938@qq.com)
   - 选择登出
   - 重新登录您的账户
   - 等待系统同步订阅信息

2. **验证订阅状态**
   - 访问 Cursor 网站: https://www.cursor.com
   - 登录您的账户
   - 在账户设置中确认 Pro Plan 订阅处于活跃状态
   - 检查付费是否正常扣款，没有过期

### 方法 4: API Keys 配置
1. **展开 API Keys 部分**
   - 在截图中看到 "API Keys" 是折叠的
   - 点击展开查看是否需要配置

2. **检查是否需要自己的 API Key**
   - 某些高级模型可能需要您自己的 API 密钥
   - 如果需要，去相应的服务提供商获取：
     - OpenAI API Key: https://platform.openai.com/api-keys
     - Anthropic API Key: https://console.anthropic.com/
   
3. **添加 API Keys（如果需要）**
   - 在 API Keys 部分添加您的密钥
   - 保存后刷新模型列表

### 方法 5: 清除缓存和设置
1. **清除应用缓存**
   ```bash
   # 在 Linux 系统上
   rm -rf ~/.cursor/Cache
   rm -rf ~/.cursor/GPUCache
   rm -rf ~/.cursor/Code\ Cache
   ```

2. **重置 Cursor 设置**（谨慎使用）
   - 备份当前设置
   - 考虑重置为默认设置
   - 重新登录账户

### 方法 6: 检查区域限制
1. **地理位置限制**
   - 某些模型可能在特定区域不可用
   - 尝试使用 VPN 切换到其他地区（如美国）
   - 重启 Cursor 查看是否出现更多模型

### 方法 7: 搜索特定模型
1. **使用搜索功能**
   - 在 "Add or search model" 搜索框中
   - 尝试搜索以下模型名称：
     - `claude`
     - `gpt-4`
     - `sonnet`
     - `opus`
     - `gemini`
   - 看是否能找到并启用这些模型

### 方法 8: 检查软件版本
1. **更新 Cursor**
   - 确保使用最新版本的 Cursor
   - 旧版本可能不支持某些新模型
   - 检查更新: Help → Check for Updates

2. **查看版本信息**
   - Help → About
   - 确认您使用的是最新稳定版

### 方法 9: 联系技术支持
如果以上方法都无效，请联系 Cursor 官方支持：

1. **通过应用内反馈**
   - Help → Report Issue
   - 详细描述问题并附上截图

2. **官方渠道**
   - 发送邮件到: support@cursor.com
   - 加入 Discord 社区寻求帮助
   - 访问论坛: https://forum.cursor.com

3. **提供以下信息**
   - 您的账户邮箱
   - Pro Plan 订阅状态
   - Cursor 版本号
   - 操作系统版本
   - 问题截图
   - 已尝试的解决方案

## 常见原因总结

### 最可能的原因：
1. ✅ **需要刷新模型列表** - 最简单的解决方案
2. ✅ **网络连接问题** - 无法获取完整的模型列表
3. ✅ **账户同步延迟** - 订阅信息未正确同步
4. ✅ **需要配置 API Keys** - 某些模型需要自己的密钥

### 不太可能的原因：
- 缓存问题
- 区域限制
- 软件版本过旧

## 建议操作顺序

**立即尝试（简单快速）：**
1. 点击右上角的刷新按钮 🔄
2. 在搜索框中输入 "claude" 或 "gpt-4" 查找模型
3. 检查 API Keys 部分是否需要配置

**如果上述无效：**
4. 重启 Cursor 应用
5. 登出后重新登录账户
6. 检查网络连接和代理设置

**最后手段：**
7. 清除缓存
8. 更新到最新版本
9. 联系官方技术支持

## 预期结果

作为 Pro Plan 用户，您应该能看到并使用：
- ✨ Claude 3.5 Sonnet（最推荐）
- ✨ Claude 3 Opus
- ✨ GPT-4 Turbo
- ✨ GPT-4
- ✨ Gemini 1.5 Pro
- 以及您当前看到的所有基础模型

## 注意事项

⚠️ **重要提醒：**
- 不要分享您的 API Keys
- 确保订阅处于活跃状态
- 某些模型可能需要额外的使用配额
- Pro Plan 通常有每月的使用限制

---

**更新时间**: 2025-11-17
**适用版本**: Cursor Pro Plan
**操作系统**: Linux (也适用于 Windows/macOS)
