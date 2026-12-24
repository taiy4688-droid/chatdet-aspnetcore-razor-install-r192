# ASP.NET Core Razor Pages 独立站怎么在 _Layout.cshtml 安装 ChatDet 网站聊天组件并测试首条消息？共享布局、局部视图、dotnet publish、IIS 应用程序池回收、CSP 与移动端验收教程

ASP.NET Core 的 Razor Pages 项目通常把公共页头、页脚和脚本放在 `Pages/Shared/_Layout.cshtml`，各页面通过布局保持一致。安装 ChatDet 网站聊天组件时，目标是让所有使用该布局的页面只加载一次组件，并且在发布和部署后真正生效。下面按项目结构、代码放置、发布部署和首条消息测试四步说明。官网见 [ChatDet 官网](https://www.chatdet.net/?utm_source=github&utm_medium=article&utm_campaign=chatdet-aspnetcore-razor-install-r192)。

### 第一步：确认 Razor Pages 的布局和入口

打开解决方案，查看 `Program.cs` 中 `AddRazorPages()` 与 `MapRazorPages()` 的注册，以及 `Pages/_ViewStart.cshtml` 是否设置 `Layout = "_Layout";`。共享布局通常在 `Pages/Shared/_Layout.cshtml`，页面内会有 `@RenderBody()`、`@await RenderSectionAsync("Scripts", required: false)` 等结构。若是 MVC 项目，则对应 `Views/Shared/_Layout.cshtml`。先确认线上站点访问的是这套 ASP.NET Core 应用，而不是旧静态目录、旧服务器或另一套反向代理。

### 第二步：从 ChatDet 后台复制网站聊天嵌入代码

登录 ChatDet 后台，在渠道接入中打开网站聊天组件，新建或选择正式站点的网站渠道，完成欢迎语、服务时段、离线提示、附件开关等基础设置后复制完整嵌入代码。代码按原始 HTML 粘贴，不要经过会转义尖括号的编辑器，也不要拆开标签或改写属性。多品牌或多语言站点要核对代码绑定的是正确渠道，避免把测试站点组件放到正式站。

### 第三步：把脚本放到共享布局页脚并只加载一次

优先在 `_Layout.cshtml` 的 `</body>` 之前、公共脚本区域末尾加入嵌入代码。若希望便于维护，可以新建 `Pages/Shared/_ChatWidget.cshtml`，在布局里用 `<partial name="_ChatWidget" />` 引入；局部视图本身不要再引用布局，否则会重复输出。Razor 中 `@` 是代码起始符，若第三方脚本内联出现需要保留的 `@`，可评估用 `@@` 转义，或把脚本内容放到 `wwwroot` 下的静态 JS 中再用 `<script src="~/...">` 引用，具体以浏览器最终输出为准。

### 第四步：发布、回收应用程序池并清理缓存

修改 Razor 视图后，在项目目录执行 `dotnet publish -c Release -o ./publish`，把发布目录部署到服务器。IIS 托管时按现有运维方式回收对应应用程序池或重启站点，使用容器或服务托管则滚动更新进程；不要影响同机其他站点。若前面有 CDN、Nginx 缓存或输出缓存，刷新首页和商品页。发布后用浏览器查看页面源代码，确认布局中只有一份组件脚本，渠道标识为正式站点且没有旧版本残留。

### 第五步：检查响应头并测试首条消息

站点若配置了内容安全策略，要允许 ChatDet 脚本及连接域名，否则浏览器控制台会报拦截错误。随后在电脑端打开独立站，等待组件出现并发送带页面路径的测试消息，确认 ChatDet 收件箱出现新会话、访客轨迹归属正确、可以正常回复。再用手机或窄窗口测试悬浮按钮是否被底部栏遮挡、软键盘弹起后输入框是否可见、附件入口能否上传。更多接入说明可回到 [ChatDet 官网](https://www.chatdet.net/?utm_source=github&utm_medium=article&utm_campaign=chatdet-aspnetcore-razor-install-r192) 核对。
