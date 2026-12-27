# Stash 覆写配置

个人向的 Stash 分流规则覆写，**不含任何节点与订阅信息**，可直接以 URL 形式安装。

## 安装

在 Stash 中：配置 → 覆写 → 添加 → 填入下面的远程地址。

```
https://raw.githubusercontent.com/uloow/stash-override/main/rules.stoverride
```

国内网络拉取 raw.githubusercontent.com 可能失败，可改用 jsDelivr：

```
https://cdn.jsdelivr.net/gh/uloow/stash-override@main/rules.stoverride
```

## 内容

- `rules`：`#!replace`，完全替换原配置的规则列表
- `rule-providers`：AI 规则集、国际站点、广告拦截、telegram、秋风广告
- `proxy-groups`：`#!replace`，节点选择 / AI / Auto / 独立节点
- `mode: rule`、`log-level: info`

## 使用前必须处理

「独立节点」组的 `proxies` 为空，需填入你自己的节点名，或直接在 Stash 中删除该组（同时把 `节点选择` 组里对它的引用删掉）。

## 覆写合并规则（Stash 官方）

| 值类型 | 修饰指令 | 行为 |
|---|---|---|
| 简单类型 | 无 | 直接覆盖 |
| 字典 | 无 | 递归键值合并 |
| 数组 | 无 | 插入到原数组**前面** |
| 字典 / 数组 | `#!replace` | 完全覆盖 |
| 数组 | `#!append` | 追加到原数组**后面** |

文件必须是 YAML，扩展名 `.stoverride`。`name`、`desc`、`author`、`homepage`、`icon`、`category`、`version`、`date` 等仅为展示用，不参与合并。

## 免责

规则源自公开规则集（Loyalsoldier、MetaCubeX、VPSDance、秋风等），按需自取。
