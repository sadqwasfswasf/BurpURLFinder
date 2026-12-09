# URLFinder Burp 插件

把 [pingc0y/URLFinder](https://github.com/pingc0y/URLFinder)（Go 命令行工具）移植成 Burp Suite 插件。
提取规则（`jsFind` / `urlFind` / `infoFind` / `jsFiler` / `urlFiler`）逐条移植自原版 `config/config.go`。

- 版本：1.1.0
- 编译目标：Montoya API 2026.2（Burp 2026.3.3 实测；2024.7+ 均可加载）
- JDK：17+（用 `--release 17` 编译）

## 安装

1. 打开 Burp Suite → **Extensions** → **Add**
2. Extension type 选 **Java**
3. 选择 `dist/URLFinder-Burp-1.1.0.jar`
4. 顶部出现 **URLFinder** 标签页即成功

> **重要**：插件默认只处理 **Target Scope 内**的目标。请先把测试域名加入 Scope
> （Target → Scope → Add），否则不会提取任何内容。

## 功能

| 能力 | 说明 |
|---|---|
| 被动监听 | 所有流经 Burp 的 HTML/JS 响应自动提取，零操作成本 |
| 主动发包 | 递归抓取发现的 JS/URL，流量走 Burp 引擎，出现在 Proxy History |
| 状态码验证 | 记录状态码、标题、响应大小、重定向位置；支持精确状态码筛选 |
| 敏感信息 | Phone / Email / IDcard / Jwt / Other 五类，可上报为 Burp Issue |
| 规则可编辑 | UI 里直接改正则，支持导入/导出原版 `config.yaml` |
| 目录 fuzz | 模式 1 目录递减 / 2 二级组合 / 3 三级组合（基于 404 链接） |
| JS 爆破 | 用已发现的 JS 目录 + 字典（`login.js` `app.js` 等）拼接候选 |
| 右键菜单 | Proxy History / Site Map 里对选中请求主动抓取或仅提取 |
| 导出 | CSV（带 BOM，Excel 不乱码）/ JSON / HTML |

## 界面

- **提取结果**：结果表 + 搜索 + 状态码筛选 + 手动输入 URL 抓取 + fuzz 触发 + 导出
  - 列：类型 / URL / **Host** / **URI** / 状态码 / 大小 / 标题 / 重定向 / 来源 / **备注**
  - 右键菜单：复制 URL / 复制 URI / 复制 Host / 复制整行 / 复制全部 / **发送到 Repeater** / 对此 URL 主动抓取
- **敏感信息**：类型 / 值 / 来源
- **日志**：运行日志
- **配置**：运行参数 + 提取规则 + 敏感信息规则 + YAML 导入导出

### 状态码为空怎么判断原因

看**备注**列：

| 备注 | 含义 |
|---|---|
| （空） | 已验证，正常 |
| `队列已满，未验证` | 验证任务被丢弃（1.0.2 起理论上不会发生，兜底标记） |
| `已访问集合超上限，未验证` | 已访问 URL 超过 20 万上限 |

## 1.1.0 新增：多维筛选面板

提取结果页新增三行筛选面板，用于快速筛查不同类型的链接。

### 筛选维度

| 维度 | 控件 | 说明 |
|---|---|---|
| **类型** | 复选框 | JS / URL / Fuzz，取消勾选即隐藏 |
| **内容** | 下拉 | 全部 / 仅接口 / 仅静态资源 / 仅其他 |
| **排除静态资源** | 复选框 | 隐藏 `.js` `.css` `.png` 等噪声 |
| **仅有响应体** | 复选框 | 只看 size > 0 的结果 |
| **状态码分组** | 复选框 | 2xx / 3xx / 4xx / 5xx / 超时其他 / 未验证 |
| **Host** | 下拉 | 只看指定域名（选项随结果自动刷新） |
| **排除词** | 输入框 | 隐藏含该关键词的结果（反向过滤） |
| **搜索** | 输入框 | 原有功能，匹配 URL/Host/URI/标题/来源/状态/备注 |

各维度是**与**关系，维度内部是**或**关系。勾选集合为空 = 该维度不限。

### 快捷按钮

- **只看 2xx** —— 一键只保留成功响应
- **只看接口** —— 一键只保留 API 路径
- **重置筛选** —— 恢复全部显示

### 内容分类规则

按 URI 特征判定，**顺序敏感**（先匹配者胜）：

1. 静态资源扩展名（最高优先级）—— `/_nuxt/a.js?v=1` 虽有查询串但仍是构建产物
2. 接口扩展名 —— `.json` `.do` `.action` `.jsp` `.php`
3. 明确页面路径 —— `/login` `/index` `/about` 不算接口
4. 接口路径特征 —— `/api/` `/v1/` `/rest/` `/service/` `/graphql`
5. **驼峰路径段** —— `/shopPath/web/order/pay` 这类 Java/Go 路由风格
6. 带查询串的动态路径
7. 其余归为「其他」

> `this.space` / `this.$route` 这类 JS 属性访问**不算扩展名**，不会被误判成静态资源。

### 筛选结果可直接使用

- 右键「复制全部 URL」→ **只复制当前筛选可见的行**
- 导出时若有筛选 → 弹窗询问「只导出筛选后 N 条」还是「导出全部 M 条」
- 面板右下角实时显示 `筛选后 N / 共 M 条`

## 1.0.2 修复：队列丢弃的根治

1.0.1 只是让丢弃**可见**（备注列 + 状态栏计数），没解决根因。1.0.2 从设计上根除。

### 根因

验证池队列容量是 `threads × 20 = 400`，而**每条提取结果都需要一个验证任务**。
真实场景下 679 条结果瞬间入队，容量 400 直接溢出 —— 实测丢弃 259 条。

### 解法：让队列在设计上不可能满

**核心论点**：每条结果最多一个验证任务，结果总数受 `maxLinks` 限制。
所以队列容量设为 `max(maxLinks + 10000, 10000)` 后，**数学上不会溢出**。

| 项 | 1.0.1 | 1.0.2 |
|---|---|---|
| 线程池 | 单池混跑验证+抓取 | **验证池 / 抓取池分离** |
| 验证队列 | `threads×20` = 400 | `maxLinks+10000` = 15000 |
| 队列实现 | `ArrayBlockingQueue`（预分配数组） | `LinkedBlockingQueue`（链表，**不预分配**） |
| 溢出行为 | 静默丢弃 | 不会溢出；万一触发也正确记账 |
| 漏验兜底 | 无 | **自动补验**（每 2 秒，队列排空后补） |
| 重复入队 | 可能（同一结果被多次提交） | `pendingVerify` 去重 |

关键点：`LinkedBlockingQueue` 的 capacity **只是计数器**，不预分配内存 ——
实测创建 50 万容量的空队列内存增量为 0。所以容量给到 15000 甚至 50 万都没有内存代价。

### 三层保险

1. **容量足够**（主解）：队列按 `maxLinks` 设定，不会满
2. **自动补验**（兜底）：每 2 秒检查，两池都排空后把仍未验证的结果重新入队
3. **手动补验**（应急）：工具栏「补验」按钮，随时手动触发

### 新增状态栏指标

`待验证 N · 验证队列 N（运行 N）· 自动补验 N` —— 「待验证」归零即代表全部验证完成。

### 复现验证

`tools/QueueCapacityCheck.java`：旧容量 400 在 679 条结果下丢弃 259 条
（与用户实测 `队列满丢弃 245` 吻合）；新容量 15000 零丢弃。9 项断言全过。

## 1.0.1 修复

| 问题 | 根因 | 修复 |
|---|---|---|
| 大量结果状态码空白 | 线程池用 `DiscardPolicy`，队列满时**静默丢弃且不抛异常**，`inFlight` 已递增但无人递减 → 计数器永久泄漏（表现为状态栏「队列 N」卡住不动），约 600 个验证任务被吞 | 换自定义拒绝策略：丢弃时正确递减计数、记录丢弃数，并把「队列已满，未验证」写回该行备注 |
| 同一个 `.js` 既是 JS 结果又是 URL 结果时，后者状态码空白 | `visited` 的 key 是 `"A"\|url`，**不含 kind**，第二个 probe 提前 return | key 改为 `"A"\|kind\|url` |
| 中文标题乱码（如 `ç¾é¢ç¾¤`） | Burp `bodyToString()` 对 GBK/GB2312 页面按 UTF-8 解码 | 新增字符集感知解码：优先 Content-Type charset，其次嗅探 `<meta charset>`，GB2312/GBK 归一化为 GB18030 |
| 缺少 URI 列 | — | 新增 **Host** 与 **URI**（path + query，保留 query）两列，导出同步 |

复现验证：`tools/PoolRejectCheck.java` —— 旧写法 20 个任务泄漏 17 个计数，修复后归零。

## 配置项

| 配置 | 对应原版 | 默认 | 说明 |
|---|---|---|---|
| 被动监听 | — | 开 | 分析所有经过 Burp 的响应 |
| 主动发包 | — | 开 | 递归抓取，走 Burp 引擎 |
| 抓取模式 | `-m` | 3 安全深入 | 1 不递归 / 2 深入 / 3 跳过危险路由 |
| 仅 Scope 内 | — | 开 | **建议保持开启** |
| 验证状态码 | `-s` | 开 | 记录状态码/标题/大小 |
| 状态码筛选 | `-s` | 空（全部） | 精确匹配，如 `200,403`；`all` = 全部 |
| 域名限定 | `-d` | 空 | 正则，限定只处理哪些域名 |
| 自定义 baseurl | `-b` | 空 | 覆盖相对路径解析基准 |
| 并发线程数 | `-t` | 20 | 原版默认 50 |
| 超时 | `-time` | 10 秒 | |
| 最大链接数 | `-max` | 5000 | 超出后丢弃并计数 |
| URL 深入层数 | `urlSteps` | 1 | |
| JS 深入层数 | `jsSteps` | 3 | |
| 目录 fuzz | `-z` | **关闭** | 高噪声，手动开启 |
| JS 爆破 | `jsFuzzPath` | **关闭** | 高噪声，手动开启 |
| fuzz 请求上限 | — | 2000 | 防组合爆炸打满目标 |
| 自定义 UA / Cookie | `-a` / `-c` | 空 | |
| 规则库 | `-i` | 原版默认 | UI 可编辑，可导入导出 YAML |

配置通过 Burp `preferences()` 持久化，关闭重开 Burp 保留。

## 与原版差异

有意的改进，都在自检里覆盖：

| 项 | 原版行为 | 本插件 | 原因 |
|---|---|---|---|
| 提取捕获组 | 固定取 `group(1)` | 取第一个非空捕获组 | 原版 `href=\|action=` 的 `action` 分支只有 group 2，被静默丢弃 |
| 相对路径解析 | 「路径目录前缀」字符串拼接 | RFC 3986 标准解析（`URI.resolve`） | 原版对 `../` 会拼错 |
| 结果去重校验 | `DOMAIN_LIKE` 正则要求 ≥3 段域名 | URI 解析 + host 校验 | 原版会把 `t.com` 这类两段域名的结果整片误杀 |
| 页面标题 | `<[tT]itle>(.*?)` 无闭合标签 | `<title[^>]*>(.*?)</title>` | 原版正则永远捕获空串 |
| YAML 转义 | 严格按规范 | 宽松保留未知转义 | 正则里的 `\*` `\+` `(` 在规范里非法但必须保留 |
| 状态码筛选 | 已修复为精确匹配 | 同（精确匹配） | 保持一致 |
| 请求发送 | 自建 HTTP client + 可选代理 | Burp 引擎 | 流量统一出现在 Proxy History，可配合 Scope/日志 |
| 递归防护 | 无（命令行单次运行） | 自流量登记表 | 插件会被自己的探测请求触发，必须防递归 |

## 安全默认值

- **仅 Scope 内**（默认开）：避免对 CDN、统计、字体等无关域名发请求
- **fuzz 与 JS 爆破默认关闭**：会产生大量请求，仅在授权明确的环境手动开启
- **危险路由跳过**（模式 3 默认）：不碰 `remove` / `delete` / `insert` / `update` / `logout`
- **有界线程池 + 队列**：队列满就丢弃并计数，不会把目标打挂
- **敏感值脱敏**：Issue 里只展示部分值（如 `138*****5678`），避免二次泄露
- **CSV 公式注入防护**：前导 `= + - @` 自动加单引号

## 构建

```bat
build.bat
```

或手动：

```bash
javac -encoding UTF-8 --release 17 -cp lib/montoya-api-2026.2.jar -d build/classes @build/sources.txt
java -cp "build/classes;lib/montoya-api-2026.2.jar" burp.urlfinder.Selftest
java -cp "build/classes;lib/montoya-api-2026.2.jar" burp.urlfinder.ExportSelftest
jar cfm dist/URLFinder-Burp-1.1.0.jar build/MANIFEST.MF -C build/classes .
```

自检：提取引擎 122 项 + 导出 39 项 + 线程池拒绝路径 5 项 + 队列容量设计 9 项。

## 目录结构

```
src/main/java/burp/urlfinder/
  UrlFinderExtension.java   入口，注册所有部件
  Config.java               运行配置
  ConfigStore.java          preferences 持久化
  Rules.java                规则库（原版正则移植）
  Yaml.java                 极简 YAML 读写（无第三方依赖）
  Extractor.java            提取引擎（与 Burp 解耦）
  Finding.java              结果模型
  LinkClassifier.java       链接分类器（类型/状态码分组/内容特征）
  ResultStore.java          结果仓库（去重 + 上限）
  CrawlEngine.java          爬取调度（线程池/深度/fuzz/验证）
  PassiveHandler.java       被动监听 HttpHandler
  ContextMenu.java          右键菜单
  IssueReporter.java        敏感信息上报 Issue
  Exporter.java             CSV/JSON/HTML 导出
  Selftest.java             提取引擎自检
  ExportSelftest.java       导出自检
  ui/
    MainTab.java            主界面
    ConfigPanel.java        配置面板
    FindingTableModel.java  结果表模型
    InfoTableModel.java     敏感信息表模型
```

## 规则说明

- `jsFind` / `urlFind` / `infoFind` 是**提取规则**，每条正则**必须包含至少一个捕获组**
- `jsFiler` / `urlFiler` 是**过滤规则**，不需要捕获组
- 配置面板会校验正则，语法错误或缺捕获组会拒绝应用并列出具体位置
- 可直接导入原版 `config.yaml`（兼容旧版 `infoFiler` 字段名）

## 已知限制

- 响应体超过 10 MB 的部分不分析（与原版 `MaxResponseBodySize` 一致）
- 图片/视频/字体/二进制响应自动跳过
- 只处理 GET / POST 的 2xx/3xx 响应
- 已访问 URL 集合上限 20 万，超出后停止新增探测（防长会话内存泄漏）
- Issue 上报依赖 `Scanner.reportIssue`（Montoya 2024.7+），旧版本静默跳过，UI 表格仍可见
