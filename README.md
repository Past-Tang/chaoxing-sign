<div align="center">

<img src="assets/logo.svg" alt="Chaoxing Auto-Sign" width="600">

# Chaoxing Auto-Sign

**超星学习通自动签到工具 · App/Web 双接口防频繁 · Cookie 持久化 · PushPlus 微信通知**

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.6%2B-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-16a34a?style=flat-square" alt="Apache 2.0"/></a>
  <img src="https://img.shields.io/badge/Status-Archived-64748b?style=flat-square" alt="Archived"/>
</p>

<p>
  <a href="#核心特性">核心特性</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#技术细节">技术细节</a> ·
  <a href="#免责声明">免责声明</a>
</p>

</div>

---

> [!NOTE]
> **此仓库已归档，不再维护。** 仅保留作为 Python 网络自动化、双接口容错与 Cookie 生命周期管理的学习参考。

## 核心特性

- **自动签到**：定时轮询课程活动，发现签到任务后自动完成。
- **双接口容错**：App API 触发频率限制时自动降级至 Web API 解析，保障稳定性。
- **Cookie 持久化**：自动登录并缓存到 `cookie.txt`，失效后自动重新认证。
- **PushPlus 微信推送**：签到完成后即时发送通知到微信。
- **指定课程过滤**：支持筛选指定课程目录，减少无效轮询。

---

## 工作原理

```mermaid
flowchart TD
    A["登录 (App API)"] --> B["获取 Cookie 并持久化至 cookie.txt"]
    B --> C[获取课程列表]
    C --> D[轮询每门课的活动列表]
    D -->|正常| E[App API 端点]
    D -->|触发限频自动切换| F[Web API 备用端点]
    E --> G[检测进行中的签到活动]
    F --> G
    G --> H[发送签到请求]
    H --> I[PushPlus 微信通知]
```

---

## 快速开始

### 环境要求

| 要求 | 说明 |
| :--- | :--- |
| Python | `>= 3.6` |
| 依赖库 | `requests`, `lxml` |

### 安装与运行

```bash
git clone https://github.com/Past-Tang/chaoxing-sign.git
cd chaoxing-sign
pip install requests lxml
```

编辑 [`chaoxing-sign.py`](chaoxing-sign.py) 顶部的用户配置区：

```python
name = ""       # 学习通账号（手机号）
passwd = ""     # 密码
itime = "4"     # 轮询间隔（秒）
token = ""      # PushPlus Token（可选，用于微信推送）
```

<details>
<summary><b>如何获取 PushPlus Token</b></summary>

1. 访问 [pushplus.plus](https://www.pushplus.plus/)
2. 微信扫码登录
3. 复制 Token 填入 `token` 变量

</details>

启动脚本：

```bash
python chaoxing-sign.py
```

---

## 技术细节

### 双接口切换机制

| 接口 | 端点 | 特点 |
| :--- | :--- | :--- |
| App API | `mobilelearn.chaoxing.com/ppt/activeAPI/taskactivelist` | 数据结构完整，存在频率限制 |
| Web API | `mobilelearn.chaoxing.com/widget/pcpick/stu/index` | 备用接口，通过 HTML 解析提取活动 |

### Cookie 生命周期

```mermaid
flowchart LR
    S[启动脚本] --> Q{本地存在 cookie.txt ?}
    Q -->|否| L[调用登录 API] --> SV["保存 Cookie（有效期 30 天）"]
    Q -->|是| RD[读取本地 Cookie] --> V{校验有效性}
    V -->|有效| RUN[进入轮询]
    V -->|失效| L
    SV --> RUN
```

---

## 免责声明

本项目基于 [Apache 2.0 License](LICENSE) 开源，仅供技术学习与研究。使用自动化脚本可能违反平台服务条款，由此产生的任何后果由使用者自行承担。
