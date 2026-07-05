# StackTabs 隐私权政策

生效日期：2026-07-05

StackTabs 是一个 Chrome 标签页管理扩展，用于标签页收纳、跨窗口搜索、分组管理、备份与同步。本隐私权政策说明 StackTabs 会处理哪些数据，以及这些数据如何被使用和保存。

## 我们处理的数据

StackTabs 会在用户主动使用相关功能时处理以下数据：

- 标签页信息：页面 URL、标题、网页图标地址，以及标签页所在窗口等用于搜索、收藏、收纳和恢复窗口的信息。
- 用户创建的数据：空间、分组、收藏标签页、窗口快照、排序、归档状态和应用设置。
- 同步状态：同步提供商类型、远端文件标识、版本信息、最近同步时间和同步错误信息。
- 同步凭证：当用户主动配置 GitHub Gist 或 WebDAV 同步时，扩展会在本机浏览器存储中保存连接所需凭证。Google Drive 同步通过 Chrome identity 获取临时访问令牌，StackTabs 不保存 Google refresh token。

StackTabs 不会收集用户的浏览历史全文、网页正文、表单内容、密码、支付信息、健康信息、通讯内容或精准位置信息。

## 数据用途

StackTabs 处理上述数据仅用于提供扩展功能：

- 搜索当前打开的标签页和已收藏页面；
- 收藏当前页、保存窗口快照、恢复窗口；
- 按空间和分组整理标签页；
- 导入、导出本地 JSON 备份；
- 在用户主动启用后，通过 Google Drive、GitHub Gist 或 WebDAV 同步 StackTabs 数据；
- 显示同步状态和错误提示。

StackTabs 不会将用户数据用于广告、画像、数据出售、信用评估或与扩展核心功能无关的目的。

## 数据保存位置

默认情况下，StackTabs 数据保存在用户本机浏览器的 `chrome.storage.local` 中。

如果用户主动启用远程同步，StackTabs 会把完整的 StackTabs 同步文件写入用户选择的远程位置：

- Google Drive App Data Folder；
- GitHub Gist；
- 用户配置的 WebDAV 服务。

远程同步是可选功能。未配置远程同步时，StackTabs 不会把用户的 StackTabs 数据上传到远程服务。

## 数据共享

StackTabs 不出售、出租或转让用户数据。

只有在用户主动启用远程同步时，StackTabs 才会把同步所需数据发送给用户选择的同步服务提供商。相关服务的数据处理规则由该服务提供商的隐私政策约束。

## 权限说明

StackTabs 使用以下 Chrome 扩展权限：

- `storage`：保存空间、分组、收藏标签页、窗口快照、设置和同步状态。
- `unlimitedStorage`：支持保存较多标签页和本地备份数据。
- `tabs`：读取当前打开标签页的 URL、标题和图标，用于搜索、跳转、收藏、收纳和恢复窗口。
- `favicon`：显示标签页图标，帮助用户识别页面。
- `alarms`：触发后台同步任务和同步防抖。
- `identity`：在用户主动启用 Google Drive 同步时，通过 Chrome identity 获取 Google OAuth 访问令牌。

StackTabs 使用以下主机权限：

- `https://api.github.com/*`：用于 GitHub Gist 同步。
- `https://gist.githubusercontent.com/*`：用于读取 Gist 文件内容。
- `https://www.googleapis.com/*`：用于 Google Drive App Data Folder 同步。
- 可选的 `https://*/*`、`http://localhost/*`、`http://127.0.0.1/*`：仅在用户主动配置 WebDAV 同步地址时请求，用于连接用户自己的 WebDAV 服务。

## 数据删除

用户可以通过以下方式删除 StackTabs 数据：

- 在扩展管理页删除空间、分组、收藏标签页或窗口快照；
- 使用浏览器扩展管理页面卸载 StackTabs，以删除本机扩展数据；
- 如果启用了远程同步，可在对应的 Google Drive、GitHub Gist 或 WebDAV 服务中删除 StackTabs 同步文件。

## 儿童隐私

StackTabs 面向一般生产力场景，不专门面向儿童，也不会有意收集儿童个人信息。

## 政策更新

如果 StackTabs 的数据处理方式发生变化，本政策会随之更新，并在更新版本中调整生效日期。
