# AstraTTS Player 🎙️

一个为 [SillyTavern](https://github.com/SillyTavern/SillyTavern) 设计的高级文本转语音（TTS）播放器扩展，集成了 [AstraTTS](https://github.com/Blackwood416/AstraTTS) 后端。

**版本**: 1.0.0 | **原作者**: kirara | **适配**: AstraTTS

---

## 🎬 项目简介

本项目基于 [st-indextts2](https://github.com/bronie-honkai/st-indextts2) 改造，将 TTS 后端从 IndexTTS2 切换为 AstraTTS。

### 核心特性

| 特性 | 说明 |
|------|------|
| 🎙️ **多角色智能配音** | 为不同AI角色分别配置音色（Avatar ID），自动匹配角色进行朗读 |
| 📚 **灵活解析模式** | GAL 模式（仅朗读对话）和听书模式（全文朗读）二选一 |
| 🖱️ **行内播放按钮** | 在对话文本中注入可点击的播放按钮，支持逐句播放 |
| ⚡ **迷你浮窗播放器** | 实时进度条、倍速调节、音量控制 |
| 💾 **智能音频缓存** | 基于 IndexedDB 的持久化缓存 |
| 🎯 **自动推理生成** | AI 回复后自动生成语音 |

---

## 📦 安装指南

### 前置要求

1. **SillyTavern** 已安装并正常运行
2. **AstraTTS 服务** 已启动
   - 默认地址：`http://127.0.0.1:5001`（通过 CORS 代理）
   - API 端点：`POST /api/tts/predict`
   - 注：AstraTTS 原生服务在 5000 端口，需通过 5001 端口的 CORS 代理访问

### 安装步骤

1. 将本扩展复制到 SillyTavern 扩展目录：

   ```
   SillyTavern/public/scripts/extensions/third-party/st-astratts/
   ├── index.js
   ├── manifest.json
   ├── style.css
   └── README.md
   ```

2. 在 SillyTavern 中启用扩展

3. 配置 TTS 服务地址（默认 `http://127.0.0.1:5000/api/tts/predict`）

---

## ⚙️ 配置选项

### 服务配置

| 选项 | 说明 | 默认值 |
|------|------|--------|
| **TTS 服务地址** | AstraTTS API 端点 | `http://127.0.0.1:5001/api/tts/predict` |
| **默认音色 ID** | 角色无配音时的备用音色 | `default` |
| **默认参考音频 ID** | 参考音频 ID | `default` |

### 音色配置

在配置面板中，为每个角色设置 **音色 ID**（对应 AstraTTS `config.yaml` 中的 Avatar Id）：

```
角色名 → 音色 ID
艾米   → chenxing
路易   → default
```

### AstraTTS 端配置

在 AstraTTS 的 `config.yaml` 中配置 Avatar：

```yaml
Avatars:
- Id: chenxing
  Name: 晨星
  UseEngineV2: false
  DefaultReferenceId: default
  References:
  - Id: default
    Name: 默认
    AudioPath: default.wav
    Text: 参考文本
    Language: zh
```

---

## 🔌 API 规范

### 文本转语音接口

**端点**：`POST {apiUrl}`

**请求体**：

```json
{
  "text": "你好，世界",
  "avatarId": "chenxing",
  "referenceId": "default",
  "speed": 1.0
}
```

**响应**：`audio/wav` 二进制数据

---

## 📝 使用示例

### 场景 1：简单对话配音

1. 点击 ⚙️ 配置按钮
2. 添加角色"艾米"，设置音色 ID 为 `chenxing`
3. 保存
4. 点击 🔊 播放

### 场景 2：自动播放

设置面板 → 勾选 **回复后自动推理** → AI 回复后自动生成语音

---

## 📚 高级用法

### 全局 API

扩展暴露 `window.AstraTTS` 全局对象：

```javascript
// 播放文本
window.AstraTTS.play('你好世界', 'chenxing', '艾米');

// 获取设置
const settings = window.AstraTTS.getSettings();

// 获取音色映射
const voiceMap = window.AstraTTS.getVoiceMap();

// 解析 VN 格式行
const result = window.AstraTTS.parseVNLine('[艾米]「你好！」');
```

---

## 📄 许可证

MIT License

---

## 致谢

- 原项目：[st-indextts2](https://github.com/bronie-honkai/st-indextts2) by kirara
- TTS 后端：[AstraTTS](https://github.com/Blackwood416/AstraTTS)
