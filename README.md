# dsh-webchat-right

`@jaychang1989/dsh-webchat` 0.7.8 的本地改造分支：把「Chat DeepSeek」从左侧图标栏
搬到**侧栏底部**（Settings 旁、账户头像上方），页面渲染改到**右侧栏标签页**，
不再占用主栏会话视图。

## 与上游的差异

| | 上游 0.7.8 | 本分支 |
|---|---|---|
| 入口 | `sidebar.panellist` 图标 | `sidebar.footer.action` 底部行 |
| 页面 | `main` 整页视图 | `sidebarRightTabs` 类型 + `sidebar.right.pane.tab` body |
| 兜底 | 无 | 无右侧栏时退回 `main` 整页 |
| 宿主半边 | 自带 | 内置（不依赖上游包） |

`keepMounted: true` 让标签页 body 在切标签、切会话、收起侧栏时都不销毁；
访客是单例，每个 body 只在真正可见时把访客定位到自己身上，因此多个会话的
keepMounted body 不会互相抢位置。

## 行为

- 点侧栏底部的 **Chat DeepSeek**：右侧栏打开（或聚焦）DeepSeek 标签页，
  会话列被压缩而不是被遮住；
- 再点一次：聚焦已有标签页（不会重复打开）；
- 侧栏收起 / 切到别的标签：页面只是隐藏，不重载；
- 登录由 Electron 持久分区（`persist:dsh-webchat-right`）保存，跨重启保留；
- 面板内 **F5 / Ctrl+R** 刷新官方页面；
- 设置页提供「重置网页登录」按钮，可清除插件内的 Cookie、本地存储和缓存后重新登录。

## 重置网页登录

登录失效、页面提示 `429 Too Many Requests` 或长时间未登录时：

1. 打开 **Settings** → **网页版登录补丁**；
2. 点击 **重置网页登录** 并确认；
3. 插件会清空分区 `persist:dsh-webchat-right` 的 Cookie、本地存储和缓存，并重新加载 `chat.deepseek.com`；
4. 在右侧栏重新登录即可。

该操作只影响插件内的网页登录，不影响 DSH 本身和其他浏览器。

## 持久分区补丁（让登录跨重启）

> **DSH 0.3.0 及更新版本**：桌面端已内置持久分区（`persist:`），本补丁只用于 0.2.x 旧版本。在新版中侧栏盾牌会显示绿色，无需再执行补丁。

DSH 桌面端给每个浏览器访客的分区是进程级、随机命名的，cookie 随进程消失。
只有 Electron 主进程能读一个分区的 cookie（含 HttpOnly），所以这一半把 cookie
写盘、下次启动前写回；页面自己的 localStorage 与 document.cookie 由浏览器半边搬运。

但上面这套快照机制有一个前提：分区名必须是固定的。原生分区名是
`dsh-sidebar-browser-${randomUUID()}`，每次进程重启都不同，cookie 也就跟着丢了。
补丁把它替换成 `"persist:"+workspace.replace(/:/g,"")`，分区名固定为
`persist:dsh-webchat-right`，cookie 与 localStorage 都会落盘，登录跨重启自然保留。

补丁只做 **37 字节的等长替换**，写入前会备份 `app.asar.orig-bak`。
在 0.2.x 上每次 DSH 升级后需要再点一次。

### 状态指示

侧栏底部右侧的盾牌图标就是补丁状态：

- 🟢 绿色（带对勾）= 补丁在位，已禁用，无需重复执行；
- 🔴 红色 = 未打补丁，重启后会丢登录，可点击；
- ⚪ 灰色 = 状态未知（接口异常时），按钮仍可点击。

### 执行方式

1. 点击盾牌图标，会弹出确认对话框；
2. 确认后，插件会尝试自动提权。在受限环境（如 AppContainer）里，
   提权可能静默失败，此时会提示「这个环境里宿主无法自动提权」，
   并把命令复制到剪贴板，你只需以管理员打开 PowerShell，粘贴执行即可；
3. 执行成功后 DSH 会自动关闭并重新打开，重新登录一次 DeepSeek，
   之后重启即可验证登录是否保留。

如果自动提权不可用，也可以直接运行仓库里的
`scripts/apply-persist.ps1`（需要管理员 PowerShell）。

## 已知边界

- 右侧栏布局按 Session 保存（`dsh.sidebar-right.v1.<sessionId>`）：换到没开过
  这个标签页的会话时，第一次需要点一下入口；
- `keepMounted` 下同一 kind 在两个分栏里同时可见时会争用单例访客（罕见，
  表现为页面在两边跳）；Level 1 未处理；
- fork 不跟随上游 npm 更新，DSH 升级后需要回归槽位契约。

## 许可

Apache-2.0，见 `NOTICE` 与上游仓库。

## 安装

### 通过 DSH profile 安装

```bash
# 在 DeepSeek Harness 的 profile 目录下
dsh install-bundle /path/to/dsh-webchat-right
```

本包不需要安装 `@jaychang1989/dsh-webchat`。

### 手动安装

1. 复制本目录到 profile 的 `node_modules/dsh-webchat-right`；
2. 在 profile 的 `cordis.patch.yml` 中添加：
   ```yaml
   - insert:
       - id: webchat-right
         name: dsh-webchat-right
   ```
3. 重启 DSH。

## 文件结构

```
dsh-webchat-right/
├── package.json          # 包元信息
├── cordis.patch.yml      # Cordis 补丁：注册插件
├── lib/
│   ├── index.js          # 宿主半边：路由、登录重置、补丁执行
│   └── client.js         # 客户端半边：UI、右侧栏、访客生命周期
├── locale/
│   ├── zh.json           # 中文元信息
│   └── en.json           # 英文元信息
├── icon.svg              # 图标
├── LICENSE               # Apache-2.0
├── NOTICE                # 许可声明
├── README.md             # 本文件
├── QUICKSTART.md         # 快速入门
├── USAGE.md              # 使用说明（中文）
├── USAGE-EN.md           # 使用说明（英文）
└── scripts/
    ├── apply-persist.ps1     # 一键应用持久分区补丁
    └── persist-partition.ps1 # 探测 / 补丁 / 还原工具
```
