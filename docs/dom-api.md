# pnpx 调试句柄 API 速查

> 这份文档由仓库里的生成器从源码静态扫描产出，手改会在体检里判红。

## 0. 形状

```
window.__pnpx     对外：插件与文档看的就是这四个作用域
  app     页面自己的开关与面板（设置 / 工具条 / 显示层 / 关于 / PWA / 设备）
  session 这一局的读写（开题 / 存档 / 分享 / 题源 / 回放 / 进度 / 历史）
  game    盘面本身（`game.game` 是 Game 实例）
  plugin  插件面对接（清单 + 本页句柄 `_self`）
```

发布构建里只挂对外那一份；调试用的内部作用域不进发布产物。

类型那一列：**读** = 取一个值；**写** = 改一个档 / 开关；**动** = 做一件事（有副作用）；**方法** = 普通函数；**值** = 非函数的属性。

## 1. 对外 `window.__pnpx`

### app

| 路径 | 类型 | 用途 | 参数 |
| --- | --- | --- | --- |
| `__pnpx.app.settings` | 对象 | 显示设置：渲染开关、字体、主题、显示图层、背景图 |  |
| `__pnpx.app.settings.showGrid` | 方法 | 显示网格线（子盘边框与格线） |  |
| `__pnpx.app.settings.setShowGrid` | 方法 | 开关网格线 | on: 布尔，true 显示 |
| `__pnpx.app.settings.dashedGrid` | 方法 | 网格线是否用虚线 |  |
| `__pnpx.app.settings.setDashedGrid` | 方法 | 开关网格虚线 | on: 布尔，true 虚线 |
| `__pnpx.app.settings.checker` | 方法 | 棋盘格底色（隔格浅底，帮助对齐） |  |
| `__pnpx.app.settings.setChecker` | 方法 | 开关棋盘格底色 | on: 布尔 |
| `__pnpx.app.settings.outlinesOnDigits` | 方法 | 给用户填的数字加外描边（背景是彩色时更容易看清） |  |
| `__pnpx.app.settings.setOutlinesOnDigits` | 方法 | 开关数字外描边 | on: 布尔 |
| `__pnpx.app.settings.gridInGrids` | 方法 | 在每个子盘内部再画一层细网格 |  |
| `__pnpx.app.settings.setGridInGrids` | 方法 | 开关子盘内的细网格 | on: 布尔 |
| `__pnpx.app.settings.emojiOutline` | 方法 | emoji 字形是否带描边 |  |
| `__pnpx.app.settings.setEmojiOutline` | 方法 | 开关 emoji 描边 | on: 布尔 |
| `__pnpx.app.settings.decoTextOutline` | 方法 | 装饰文字（题名等）是否带描边 |  |
| `__pnpx.app.settings.setDecoTextOutline` | 方法 | 开关装饰文字描边 | on: 布尔 |
| `__pnpx.app.settings.highlightPeers` | 方法 | 同时高亮同行 / 同列 / 同宫的格 |  |
| `__pnpx.app.settings.highlightConflictCands` | 方法 | 高亮与已知数字冲突的候选数 |  |
| `__pnpx.app.settings.highlightSame` | 方法 | 高亮与选中格数字相同的格 |  |
| `__pnpx.app.settings.highlightPeerLine` | 方法 | 高亮同行 / 同列（不含同宫） |  |
| `__pnpx.app.settings.highlightPeerBox` | 方法 | 高亮同宫（3×3 子盘） |  |
| `__pnpx.app.settings.setHighlightPeers` | 方法 | 同时开关"同行同列"与"同宫"两项高亮 | on: 布尔 |
| `__pnpx.app.settings.setHighlightConflictCands` | 方法 | 开关冲突候选高亮 | on: 布尔 |
| `__pnpx.app.settings.setHighlightSame` | 方法 | 开关同数高亮 | on: 布尔 |
| `__pnpx.app.settings.setHighlightPeerLine` | 方法 | 开关同行同列高亮 | on: 布尔 |
| `__pnpx.app.settings.setHighlightPeerBox` | 方法 | 开关同宫高亮 | on: 布尔 |
| `__pnpx.app.settings.boardFont` | 方法 | 盘面数字当前用的字体档 |  |
| `__pnpx.app.settings.emojiFace` | 方法 | 盘面 emoji 当前用的字形档 |  |
| `__pnpx.app.settings.setEmojiFace` | 方法 | 换 emoji 字形档 | name: 字形档名（见 fonts.getEmojiPref() 的取值） |
| `__pnpx.app.settings.webFont` | 方法 | 网页字体是否已就绪 |  |
| `__pnpx.app.settings.setTextFont` | 方法 | 换文字字体档 | name: 字体档名 |
| `__pnpx.app.settings.applySiteSettings` | 方法 | 一次性套一组站点设置（网格 / 高亮 / 字体…） | opts: 设置对象，字段同上面那些 |
| `__pnpx.app.settings.prefs` | 方法 | 当前整套界面偏好的只读快照（所有开关的现值） |  |
| `__pnpx.app.settings.sound` | 方法 | 音效状态：静音 / 音量 / 各事件响过几次 |  |
| `__pnpx.app.settings.setSoundMuted` | 方法 | 静音或取消静音 | on: 布尔，true 静音 |
| `__pnpx.app.settings.setSoundOn` | 方法 | 开或关音效（setSoundMuted 的反向写法） | on: 布尔，true 开 |
| `__pnpx.app.settings.toggleTheme` | 方法 | 在深色 / 浅色主题之间切换 |  |
| `__pnpx.app.settings.glass` | 方法 | 界面玻璃质感：偏好那一档 / 实际生效那一档 / 机器支不支持 |  |
| `__pnpx.app.settings.setGlass` | 方法 | 换玻璃档位 | level: 档位名（off / normal / ultra 之一） |
| `__pnpx.app.settings.mode` | 方法 | 渲染模式：偏好那一档与实际生效那一档 |  |
| `__pnpx.app.settings.hideUserInput` | 方法 | 隐藏用户填的数字 |  |
| `__pnpx.app.settings.hideCandidates` | 方法 | 隐藏候选数 |  |
| `__pnpx.app.settings.hideDeco` | 方法 | 隐藏绘图标注（笔迹 / 线 / 图形） |  |
| `__pnpx.app.settings.hideCellColors` | 方法 | 隐藏背景色标注 |  |
| `__pnpx.app.settings.setHideUserInput` | 方法 | 开关"隐藏用户输入" | on: 布尔 |
| `__pnpx.app.settings.setHideCandidates` | 方法 | 开关"隐藏候选数" | on: 布尔 |
| `__pnpx.app.settings.setHideDeco` | 方法 | 开关"隐藏绘图标注" | on: 布尔 |
| `__pnpx.app.settings.setHideCellColors` | 方法 | 开关"隐藏背景色" | on: 布尔 |
| `__pnpx.app.settings.photo` | 方法 | 自定义背景图的现状（设没设 / 地址 / 不透明度） |  |
| `__pnpx.app.settings.setPhoto` | 方法 | 用图片地址当背景图 | url: 图片地址 |
| `__pnpx.app.settings.setPhotoAlpha` | 方法 | 改背景图不透明度 | a: 0~1 |
| `__pnpx.app.settings.clearPhoto` | 方法 | 清掉背景图 |  |
| `__pnpx.app.settings.backdrop` | 方法 | 画布底板那一档：true 自定义 / false 纯底色 |  |
| `__pnpx.app.settings.setBackdrop` | 方法 | 拨"背景"那一档 | on: 布尔 |
| `__pnpx.app.settings.paperFrame` | 方法 | 纸张外框那一档：none / shadow / line |  |
| `__pnpx.app.settings.setPaperFrame` | 方法 | 换纸张外框 | mode: none / shadow / line |
| `__pnpx.app.tools` | 对象 | 工具条与面板：输入面板、着色、源码编辑器、导出、帮助 |  |
| `__pnpx.app.tools.pane` | 方法 | 工具那一边现在开着哪块面板 |  |
| `__pnpx.app.tools.groups` | 方法 | 两边面板的开合状态（工具 / 模式） |  |
| `__pnpx.app.tools.togglePanes` | 方法 | 两边一起收起 / 按原样恢复 |  |
| `__pnpx.app.tools.noteScope` | 方法 | 一键标注的范围 |  |
| `__pnpx.app.tools.setNoteScope` | 方法 | 换一键标注范围 | scope: grid / all |
| `__pnpx.app.tools.autoNote` | 方法 | 落子后是否自动补标 |  |
| `__pnpx.app.tools.setAutoNote` | 方法 | 开关自动补标 | on: 布尔 |
| `__pnpx.app.tools.autoSingle` | 方法 | 落子后是否自动填入唯一余数 |  |
| `__pnpx.app.tools.setAutoSingle` | 方法 | 开关自动填入唯一余数（裸单 + 隐性唯一，推不出来就停） | on: 布尔 |
| `__pnpx.app.tools.markCenter` | 方法 | 一键标注 / 落子后自动补标是否写中注 |  |
| `__pnpx.app.tools.setMarkCenter` | 方法 | 开关"一键标注使用中注" | on: 布尔 |
| `__pnpx.app.tools.helpRowCount` | 方法 | 帮助卡片里列了多少条快捷键 |  |
| `__pnpx.app.tools.keymapCount` | 方法 | 键位表里一共多少条 |  |
| `__pnpx.app.tools.exportInfo` | 方法 | 最近一次导出 / 打印烘的那一帧的诊断快照 |  |
| `__pnpx.app.tools.exportFormats` | 方法 | 导出图片支持的三档格式 |  |
| `__pnpx.app.tools.exportFormat` | 方法 | 现在选中的导出格式 |  |
| `__pnpx.app.tools.exportSheet` | 方法 | 导出一张图片 | withSolution: 布尔，带不带答案；format: 格式名（省略用当前选中那档） |
| `__pnpx.app.tools.codeOpen` | 方法 | 开合"源码"对话框 | on: 布尔，省略则切换 |
| `__pnpx.app.tools.codeText` | 方法 | 源码树现在摊开的全文 |  |
| `__pnpx.app.tools.codeFold` | 方法 | 折叠 / 展开源码树的一处 | path: 那一处的路径 |
| `__pnpx.app.tools.codeRows` | 方法 | 源码树的行清单（行号 / 种类 / 路径 / 能否折叠） |  |
| `__pnpx.app.tools.codeVisible` | 方法 | 源码对话框开着没 |  |
| `__pnpx.app.tools.codeHidden` | 方法 | 某一路径当前是否被折叠隐藏 | path: 路径 |
| `__pnpx.app.tools.codeEdit` | 方法 | 改源码里的一行 | no: 行号；value: 新内容 |
| `__pnpx.app.tools.codePreviewNow` | 方法 | 把当前编辑立刻预览一次 |  |
| `__pnpx.app.tools.codeApply` | 方法 | 应用所有未提交的源码编辑 |  |
| `__pnpx.app.tools.codeRevert` | 方法 | 还原源码编辑 |  |
| `__pnpx.app.tools.codeResult` | 方法 | 上一次应用 / 还原的结果文字 |  |
| `__pnpx.app.tools.codeHover` | 方法 | 悬停源码某一行（联动盘面高亮） | no: 行号 |
| `__pnpx.app.tools.codeLocate` | 方法 | 点盘面一格，定位到源码里对应的行 | cell: 格号 |
| `__pnpx.app.tools.codeFocus` | 方法 | 现在标着哪些格 |  |
| `__pnpx.app.tools.codeHits` | 方法 | 源码行与盘面元素的对应索引 |  |
| `__pnpx.app.tools.codeMap` | 方法 | 源码 ↔ 盘面映射的摘要 |  |
| `__pnpx.app.tools.codeMapAt` | 方法 | 某一格在源码里的位置 | cell: 格号 |
| `__pnpx.app.tools.padMode` | 方法 | 输入面板当前模式：digit = 填数 / candidate = 标候选 |  |
| `__pnpx.app.tools.colorTarget` | 方法 | 当前着色目标（哪一层吃这个颜色） |  |
| `__pnpx.app.tools.setColorTarget` | 方法 | 换着色目标 | t: 目标名（数字或档名） |
| `__pnpx.app.tools.activeColor` | 方法 | 当前选中的颜色 |  |
| `__pnpx.app.tools.isMarkerMode` | 方法 | 是不是在标候选 |  |
| `__pnpx.app.tools.markCycle` | 方法 | 「画一笔换一色」开着没 |  |
| `__pnpx.app.tools.toggleDrawCycle` | 方法 | 开关「画一笔换一色」 |  |
| `__pnpx.app.tools.cycleColor` | 方法 | 切到下一个笔色 |  |
| `__pnpx.app.tools.setPadMode` | 方法 | 切换输入面板模式 | mode: digit / candidate |
| `__pnpx.app.chrome` | 对象 | 启动淡入与界面浮条（等一会儿再显示界面那一步） |  |
| `__pnpx.app.chrome.chrome` | 方法 | 启动淡入与界面浮条（等一会儿再显示界面那一步） |  |
| `__pnpx.app.chrome.chromeOpacity` | 方法 | 某个元素此刻的计算不透明度 | sel: CSS 选择器 |
| `__pnpx.app.chrome.revealChrome` | 方法 | 把"等一会儿再显示界面"这一步跳过 | instant: 布尔，true 立刻显示 |
| `__pnpx.app.chrome.uiStrip` | 方法 | 藏界面之后上沿那条细浮条的状态 |  |
| `__pnpx.app.chrome.sheetBox` | 方法 | 移动端整幅面板的几何自查（两条沿 / 视口 / 画布） |  |
| `__pnpx.app.about` | 对象 | “关于”对话框：打开 / 关掉 / 它显示的那几串 |  |
| `__pnpx.app.about.open` | 值 | 打开"关于"对话框 | opts: 打开选项，可省略 |
| `__pnpx.app.about.close` | 值 | 关掉"关于"对话框 |  |
| `__pnpx.app.about.facts` | 值 | 关于卡该显示的那几串（品牌 / 版本 / 构建标识 / 授权） |  |
| `__pnpx.app.pwa` | 对象 | service worker：现场读数 / 问有没有新版 / 注销 |  |
| `__pnpx.app.pwa.info` | 值 | service worker 的现场读数 |  |
| `__pnpx.app.pwa.update` | 值 | 问一次"有新版要不要换" |  |
| `__pnpx.app.pwa.unregister` | 值 | 注销 service worker |  |
| `__pnpx.app.device` | 对象 | 设备档与指针：移动端那一档、平移模式、窄屏判据、多选 |  |
| `__pnpx.app.device.panMode` | 方法 | 平移模式开着没 |  |
| `__pnpx.app.device.setPanMode` | 方法 | 开关平移模式 | on: 布尔 |
| `__pnpx.app.device.panDefault` | 方法 | 平移模式默认档的纯判据 | coarse: 是否粗指针；hover: 是否有 hover |
| `__pnpx.app.device.mobileUi` | 方法 | "移动端"那一档开着没 |  |
| `__pnpx.app.device.mobileFor` | 方法 | "移动端"那一档的纯判据 | touch: 是否触摸；narrow: 是否窄视口 |
| `__pnpx.app.device.setMobileUi` | 方法 | 开关"移动端"那一档（手测用） | on: 布尔 |
| `__pnpx.app.device.deviceMode` | 方法 | 设备档：mobile / desktop |  |
| `__pnpx.app.device.setDeviceMode` | 方法 | 换设备档 | mode: 'mobile' / 'desktop' / 'auto' |
| `__pnpx.app.device.nextDeviceMode` | 方法 | 切到下一个设备档 |  |
| `__pnpx.app.device.pointerHint` | 方法 | 主指针那两项的实测读数（只给探针 / 用例） |  |
| `__pnpx.app.device.narrow` | 方法 | 现在算不算窄屏 |  |
| `__pnpx.app.device.narrowMaxPx` | 方法 | 窄屏判据的视口宽上限（像素） |  |
| `__pnpx.app.device.multiSelect` | 方法 | 多选模式开着没 |  |
| `__pnpx.app.device.setMultiSelect` | 方法 | 开关多选模式 | on: 布尔 |
| `__pnpx.app.cursor` | 对象 | 纸笔光标当前那一态 |  |
| `__pnpx.app.cursor.cursor` | 方法 | 纸笔光标当前那一态 |  |

### session

| 路径 | 类型 | 用途 | 参数 |
| --- | --- | --- | --- |
| `__pnpx.session.open` | 对象 | 开一局：按题号 / 地址 / 正文 / 题源 id / 内置示例 |  |
| `__pnpx.session.open.openTarget` | 方法 | 按题号 / 地址 / 正文打开一局 | text: 题号、题目页地址或题面正文 |
| `__pnpx.session.open.openById` | 方法 | 按题源 id 打开 | id: 题源 id；opts: 打开选项 |
| `__pnpx.session.open.openPayload` | 方法 | 按一段带载荷的正文打开 | text: 正文 |
| `__pnpx.session.open.openDefaultPuzzle` | 方法 | 铺一张已知的干净盘面（探针常用） |  |
| `__pnpx.session.open.openPicker` | 方法 | 弹出"打开题目"面板 |  |
| `__pnpx.session.open.pickerHeld` | 方法 | "打开题目"面板是不是正强制挡着（默认开局那道闸） |  |
| `__pnpx.session.save` | 对象 | 存档：状态摘要、落盘、读档、回收站 |  |
| `__pnpx.session.save.info` | 方法 | 这一局的状态摘要（载入没 / 多少格 / 题源…） |  |
| `__pnpx.session.save.saveInfo` | 方法 | 上一次落盘的诊断信息（字节数 / 步数 / 世界盘尺寸 / 键名） |  |
| `__pnpx.session.save.storeBackend` | 方法 | 存档后端实际用的是哪一个（localStorage / IndexedDB） |  |
| `__pnpx.session.save.saveSlot` | 方法 | 当前存档位的键名 |  |
| `__pnpx.session.save.readSave` | 方法 | 读一份存档的原文 | slug: 题面 slug |
| `__pnpx.session.save.saveDetail` | 方法 | 读一份存档的明细（用了哪一份 / 两份坏没坏 / 各自 rev） | slug: 题面 slug |
| `__pnpx.session.save.saveSource` | 方法 | 存档里那份题目来源还原成带原文的样子 | slug: 题面 slug |
| `__pnpx.session.save.saveStore` | 方法 | 本机存档总账（存档位 / 回收站 / 题干池各占多少） |  |
| `__pnpx.session.share` | 对象 | 分享：链接与正文、按正文铺局 |  |
| `__pnpx.session.share.shareLink` | 方法 | 现在这一局的分享链接 | opts: { progress: false } = 不带进度 |
| `__pnpx.session.share.sharePayload` | 方法 | 分享正文（可读文本，等价于落下来的 .pnpx.txt） | opts: 同上 |
| `__pnpx.session.share.applyShare` | 方法 | 按一段分享正文铺这一局的起点 | t: 分享正文 |
| `__pnpx.session.source` | 对象 | 题源：绑定 / 解绑 / 重取 / 评分 |  |
| `__pnpx.session.source.source` | 方法 | 这一局绑的 lmd 页（没绑给 null） |  |
| `__pnpx.session.source.bindSource` | 方法 | 按题号 / 题目页地址绑定题源 | t: 题号或题目页地址 |
| `__pnpx.session.source.unbindSource` | 方法 | 解绑题源 |  |
| `__pnpx.session.source.sourceRecall` | 方法 | 零请求地按 sudokupad 题号把本机记着的绑定带过来 |  |
| `__pnpx.session.source.sourceRate` | 方法 | 题源评分那一段（打开详情时刷一次） |  |
| `__pnpx.session.source.refreshSource` | 方法 | 重新取一次题源那一页 |  |
| `__pnpx.session.source.sourceFetches` | 方法 | 这一会话取了几次题源那一页 |  |
| `__pnpx.session.source.fitTitleNums` | 方法 | 题名药丸里那排 chip 的取舍（放不下时收了哪几颗） |  |
| `__pnpx.session.replay` | 对象 | 回放与计时：导入 / 导出 / 暂停 / 重开 |  |
| `__pnpx.session.replay.importReplay` | 方法 | 把一段 sudokupad .replay 铺到当前这张盘上 | t: .replay 正文 |
| `__pnpx.session.replay.readReplay` | 方法 | 只看不铺地解析一段 .replay | t: .replay 正文 |
| `__pnpx.session.replay.exportReplayFile` | 方法 | 把这一局的回放编成文件并落盘 | opts: { download: false } 只拿字节 |
| `__pnpx.session.replay.exportSdpReplay` | 方法 | 导出成 sudokupad 能读的 .replay | opts: 同上 |
| `__pnpx.session.replay.readReplayFile` | 方法 | 只看不铺地解析一份回放文件（文本或二进制都认） | t: 回放内容 |
| `__pnpx.session.replay.replayText` | 方法 | 二进制回放容器转成同容器的文本形态 | bytes: 二进制内容 |
| `__pnpx.session.replay.isPaused` | 方法 | 计时是不是暂停着 |  |
| `__pnpx.session.progress` | 对象 | 进度文本：导出 / 导入 / 面板开合 |  |
| `__pnpx.session.progress.progressText` | 方法 | 这一局的导出文本（顺带当"编得出来吗"的探针） |  |
| `__pnpx.session.progress.importProgress` | 方法 | 贴一段进度文本回来 | t: 进度文本 |
| `__pnpx.session.progress.progressPanel` | 方法 | 开合进度对话框 | on: 布尔，省略则切换 |
| `__pnpx.session.history` | 对象 | 撤销与重做 |  |
| `__pnpx.session.history.undo` | 值 | 撤销上一步 |  |
| `__pnpx.session.history.redo` | 值 | 重做刚撤销的那一步 |  |

### game

| 路径 | 类型 | 用途 | 参数 |
| --- | --- | --- | --- |
| `__pnpx.game.puzzle` | 对象 | 题面相关（题面本体走 game.game.puzzle） |  |
| `__pnpx.game.puzzle.refreshSource` | 方法 | 重新取一次这一局的题源那一页 |  |
| `__pnpx.game.solver` | 对象 | 求解器一族：填候选 / 清候选 / 填解 / 难度 |  |
| `__pnpx.game.solver.solverReady` | 方法 | 求解器在不在 |  |
| `__pnpx.game.solver.fillAllCandidates` | 方法 | 整盘填满候选 |  |
| `__pnpx.game.solver.clearAllMarks` | 方法 | 清掉整盘候选 |  |
| `__pnpx.game.solver.trimConflictingMarks` | 方法 | 删掉与已知数字冲突的候选 |  |
| `__pnpx.game.solver.fillSolution` | 方法 | 把正解填到盘上 |  |
| `__pnpx.game.solver.difficulty` | 方法 | 难度读数（没算 / 没算出来是 null，失败是 { error }） |  |
| `__pnpx.game.solver.rate` | 方法 | 现场重算一遍难度 |  |
| `__pnpx.game.input` | 对象 | 取题通路与用时读数 |  |
| `__pnpx.game.input.fetchMode` | 方法 | 取题通路：auto / proxy / client |  |
| `__pnpx.game.input.setFetchMode` | 方法 | 改取题通路 | m: auto / proxy / client |
| `__pnpx.game.input.fetchRoutes` | 方法 | 账本里题源最近的结论 |  |
| `__pnpx.game.input.lastFetch` | 方法 | 最近一次实际走了哪条取题通路 |  |
| `__pnpx.game.input.clockMs` | 方法 | 这一局已用多少毫秒 |  |
| `__pnpx.game.edit` | 对象 | 剪贴板：复制 / 粘贴 |  |
| `__pnpx.game.edit.clipboard` | 方法 | 内部剪贴板现在是什么 |  |
| `__pnpx.game.edit.copySelection` | 方法 | 复制当前选区（返回片段文本与 TSV） |  |
| `__pnpx.game.edit.pasteText` | 方法 | 把一段文本当剪贴板内容粘进去 | t: 文本 |
| `__pnpx.game.links` | 对象 | 格上链接与跳转 |  |
| `__pnpx.game.links.jumpLink` | 方法 | 某一格上挂的链接（没有给 null） | cell: 格号，省略用当前选中格 |
| `__pnpx.game.links.jumpFollow` | 方法 | 去那一格链接说的地方 | cell: 格号 |
| `__pnpx.game.links.jumpInside` | 方法 | 题内回来点（anchor 那一档） |  |
| `__pnpx.game.links.jumpInsideBack` | 方法 | 回到刚才那一格 |  |
| `__pnpx.game.links.jumpBoss` | 方法 | 这一格是不是自动识别出来的 Boss 格 | cell: 格号，省略用当前选中格 |
| `__pnpx.game.links.jumpTip` | 方法 | 悬停提示现在写着什么（空串 = 没显示） |  |
| `__pnpx.game.setFog` | 值 | 开 / 关迷雾（只影响画不画，数据一格不少） | on: 布尔 |
| `__pnpx.game.fitBoard` | 值 | 把盘面缩放到刚好占满视口 |  |
| `__pnpx.game.fitAll` | 值 | 看全盘（含所有子盘） |  |
| `__pnpx.game.noteScope` | 方法 | 一键标注的范围 |  |
| `__pnpx.game.setNoteScope` | 方法 | 换一键标注范围 | scope: grid / all |
| `__pnpx.game.autoNote` | 方法 | 落子后是否自动补标 |  |
| `__pnpx.game.setAutoNote` | 方法 | 开关自动补标 | on: 布尔 |
| `__pnpx.game.autoSingle` | 方法 | 落子后是否自动填入唯一余数 |  |
| `__pnpx.game.setAutoSingle` | 方法 | 开关自动填入唯一余数（裸单 + 隐性唯一，推不出来就停） | on: 布尔 |
| `__pnpx.game.markCenter` | 方法 | 一键标注 / 落子后自动补标是否写中注 |  |
| `__pnpx.game.setMarkCenter` | 方法 | 开关"一键标注使用中注" | on: 布尔 |
| `__pnpx.game.game` | 实例 | `game` 是 Game 实例：盘面真身（题目 / 状态 / 选区 / 求解都在它的 212 个成员里） | 见下一节 |

### plugin

| 路径 | 类型 | 用途 | 参数 |
| --- | --- | --- | --- |
| `__pnpx.plugin._self` | 值 | 本页句柄 —— 插件从这里取 app / session / game |  |
| `__pnpx.plugin.list` | 方法 | 已装插件清单（现在恒为空数组，插件机制定下来之后由注册表填） |  |
| `__pnpx.plugin.version` | 值 | 插件接口的版本号（跟着产品版本走） |  |

#### `__pnpx.game.game` 的成员（232 条）

| 成员 | 类型 | 用途 | 参数 |
| --- | --- | --- | --- |
| `values` | getter | 给定 + 用户填数（每格一个数，0 = 空）—— 渲染与冲突判定读它 |  |
| `userValues` | getter | 只装**用户自己填的**数（迷雾里只显示这些；题面给定数不算） |  |
| `given` | getter | 每格是不是题面给定的（1 = 给定数，用户改不了） |  |
| `marks` | getter | 用户候选的低位段（Uint32Array，bit 0..31 一格一个） |  |
| `marksHi` | getter | 用户候选的高位段（bit 32..63，字母 V..Z 与「0」在这个段里） |  |
| `cmarks` | getter | 用户中注的低位段（画在格心，与候选同一套掩码口径） |  |
| `cmarksHi` | getter | 用户中注的高位段 |  |
| `colors` | getter | 底色位掩码（bit i = 色号 i+1；一格最多叠几种色） |  |
| `candColors` | getter | 候选数字的染色（每格 CAND_COLOR_STRIDE 个 u32，4 位一档） |  |
| `conflict` | getter | 值冲突标志（1 = 这一格与别的格撞了；只标"看得见的"冲突） |  |
| `conflictMarks` | getter | 候选冲突的低位段（只标冲突的那一个数） |  |
| `conflictMarksHi` | getter | 候选冲突的高位段 |  |
| `conflictCmarks` | getter | 中注冲突的低位段 |  |
| `conflictCmarksHi` | getter | 中注冲突的高位段 |  |
| `conflictSubsetMarks` | getter |  |  |
| `conflictSubsetCmarks` | getter |  |  |
| `createTimeline` `()` | 方法 | 给这一局造一条时间线（撤销 / 重做靠它） |  |
| `previewPuzzle` `(puzzle)` | 方法 | 预览一道题面（不落盘、不进时间线） | puzzle: 题面对象 |
| `load` `(input, opts = {})` | 方法 | 载入一局（题面 + 来源） | input: 题面或载荷；opts: 打开选项 |
| `allocate` `()` | 方法 | 按题目尺寸重开那五个用户状态数组（值 / 候选 / 中注 / 底色 / 笔迹） |  |
| `loadPayload` `(text, from = '', opts = {})` | 方法 | 按一段带载荷的正文载入 | text: 正文；from: 来源标记；opts: 打开选项 |
| `loadInput` `(text, opts = {})` | 方法 | 按用户输入（题号 / 地址 / 正文）载入 | text: 输入；opts: 打开选项 |
| `fetchPayload` `(id, opts = {})` | 方法 | 按题源 id 取回题目载荷 | id: 题源 id；opts: 打开选项 |
| `loadById` `(id, opts = {})` | 方法 | 按题源 id 载入一局 | id: 题源 id；opts: 打开选项 |
| `resetBoard` `()` | 方法 | 把盘面重置回题目的给定状态（清掉用户填的） |  |
| `boardClean` `()` | 方法 | 盘面是不是干净的（没填过 / 没标过 / 没涂过） |  |
| `apply` `(kind, cell, arg)` | 方法 | 按一条编辑动作改盘（时间线里的原子操作） | kind: 动作种类；cell: 格号；arg: 动作参数 |
| `restoreInkRows` `(state)` | 方法 | 把墨迹行装回来 | state: 存档状态 |
| `restore` `(state)` | 方法 | 按一份快照把整盘状态装回来 | state: 快照对象 |
| `resync` `(state)` | 方法 | 把渲染器与模型重新对齐（改过数据之后调） | state: 当前状态 |
| `importLog` `(bytes, count, groups, origin, dropped = 0, times)` | 方法 | 按一段操作日志把步骤重放出来 | bytes: 日志字节；count: 条数；groups: 分组；origin: 来源；dropped: 丢掉的条数；times: 时间戳 |
| `applySelectionState` `(cells, liveCells)` | 方法 | 把选中态装回来 | cells: 选中格；liveCells: 仍存活的格 |
| `syncSelectionFromLog` `()` | 方法 | 日志改了选区（Select / Deselect 步）：实时选区跟着日志走 |  |
| `_masksFrom`（私有） `(cells)` | 方法 | 把值数组编成掩码数组 | cells: 世界格号数组 |
| `_cellsFrom`（私有） `(masks)` | 方法 | 把掩码数组还原成值数组 | masks: 掩码数组 |
| `touch` `(cell)` | 方法 | 把某一格标脏（下一趟只重算它） | cell: 世界格号 |
| `conflictVisible` `()` | 方法 | 参与冲突判定的"可见数字"掩码：**迷雾外 + 雾里玩家自己填的格**（用户填的数画在雾之上）。 候选数标注与迷雾下的已有数值产生了冲突标红。应当改为仅对迷雾外和迷雾上的可见数字 显示冲突标红—— 雾下的给定数看不见，就不该让同单元的候选（或别的数字）跟着标红。 返回 null = 没开迷雾：全都算可见，省掉一次掩码分配（9×9 与无雾盘照旧）。 |  |
| `refreshConflicts` `()` | 方法 | 重算冲突标记（值冲突 + 候选冲突 + **变体约束违规**）。整盘重算是"每个有值的子盘扫一遍单元"， 但只把**真的变了**的格子标脏 —— 渲染代价仍与变化量成正比。 返回变化的格子数。 变体约束那一半是**增量**的：只在 `g.violationDirty` 里那几格所属的约束上重跑 （`prune` 很贵：0dw3 全跑 143 ms，单点增量 0.023 ms）。`violationDirty === null` ⇒ 整盘。 |  |
| `markViolationDirty` `(cell)` | 方法 | 记一个「值变了」的格（变体约束按它推要重跑哪些） | cell: 世界格号 |
| `markViolationDirtyAll` `()` | 方法 | 下一趟冲突重算走**整盘**那一档（换题 / 载入 / 批尾这类"说不清脏了哪几格"的场合）。 |  |
| `fullRefreshNow` `()` | 方法 | 从关键帧恢复 / 批量动作之后：整盘重读一次（否则画面停在旧状态） |  |
| `refresh` `()` | 方法 | 让渲染器重画一次（数据改了之后） |  |
| `fogHidden` `()` | 方法 | 迷雾遮住的格数（状态栏用）；迷雾关着就是 0。 **不能只在 refresh() 里算一次**：落子 / 标候选走的是单格脏更新，根本不经过 refresh —— 而"填对就把这一片点亮"恰恰是随落子变的（`revealMask` 是 values 的纯函数，重算很便宜）。 |  |
| `buildValues` `()` | 方法 | values = 给定数 + 用户填数（原地重建，数组引用不变） |  |
| `boardFor` `(gridIndex)` | 方法 | 某一个子盘对象 | gridIndex: 子盘序号 |
| `boardsFrom` `(gridIndex, values, exact = false)` | 方法 | 某个子盘里的那批格（可只取有值的） | gridIndex: 子盘序号；values: 只看有值的；exact: 精确匹配 |
| `viewValues` `()` | 方法 | **玩家视图**的那份 values：把**迷雾下那些看不见的预置数当成空格**（= 清 0）—— 雾下的给定数玩家 根本看不见，拿它去算就等于"凭空替玩家扣掉几个候选"。玩家自己填的数照旧算（那是他写下去的、 画在雾之上，见 `conflictVisible`）。 谁读这份视图：**候选视图**（`boardFor()` 那份缓存 —— 状态栏 / 提示挑格 / 候选显示都读它）、 **一键标注**（`Kind.MarksAll`）。都是"告诉玩家什么"的活。 谁**不**读：**校验 / 查错**（对着题面预置的正解看，走真相 `g.values`）与**填入解**（按题面正解铺满）—— 那两件事盯着的是"这道题本身对不对"，不是"玩家现在看到什么"。 没有"被遮住的预置数"（或没开迷雾）时返回 null ⇒ 调用方按 `g.values` 走。 |  |
| `activeGrid` `()` | 方法 | 选区落在哪个子盘（没选区时取第一个"按数独规则"的子盘，状态栏与解题器才有个落点）。 有选区就**以选区为准，包括 -1**：变种盘上的"元线索格"（题面里游离的给定数）不属于任何子盘， 这时回落到第一个子盘只会让状态栏指着一盘不相干的棋、候选也给错。 |  |
| `candidateScope` `(grid)` | 方法 | 某一格候选该落在哪个子盘 | grid: 子盘 |
| `candidateMask` `(grid, entry, cell)` | 方法 | 某一格上记着哪些候选（位掩码） | cell: 世界格号 |
| `updateCandidates` `()` | 方法 | 重算候选（成批时推到批尾算一次） |  |
| `maskOf` `(cell)` | 方法 | 某一格上记着哪些候选（位掩码） | cell: 世界格号 |
| `countCandidates` `(cell)` | 方法 | 某一格候选的个数 | cell: 世界格号 |
| `singleCandidate` `(cell)` | 方法 | 这一格是不是只剩一个候选 | cell: 世界格号 |
| `engine` | getter | 当前题目用的引擎实例（求解 / 校验都走它） |  |
| `recordSelection` `(next)` | 方法 | 把一批格记成当前选区 | next: 世界格号数组 |
| `beginSelectionGesture` `()` | 方法 | 按下开始一次选区手势 |  |
| `endSelectionGesture` `()` | 方法 | 抬起结束这一次选区手势 |  |
| `selectCell` `(cell, additive = false)` | 方法 | 选中一格（替换当前选区） | cell: 世界格号；additive: 是否加选 |
| `setSelection` `(cells)` | 方法 | 直接设成这批格 | cells: 世界格号数组 |
| `select` `(index)` | 方法 | 选中一格（负数或省略 = 清空选区） | index: 世界格号 |
| `toggleSelect` `(index)` | 方法 | 加选 / 减选一格 | index: 世界格号 |
| `hover` `(index)` | 方法 | 把悬停态挪到某一格 | index: 世界格号 |
| `brushSelect` `(cell, mode = 'add')` | 方法 | 笔刷式刷选（拖过的都选中） | cell: 世界格号；mode: add / remove |
| `marqueeSelect` `(anchor, row, col, base = null, mode = 'add')` | 方法 | 框选（矩形里的都选中） | anchor: 起点格；row、col: 终点行列；base: 起点选区；mode: add / remove |
| `grouped` `(fn)` | 方法 | 把当前选区按「同一组」（笼 / 区域）铺到每个格上再跑一次 | fn: 对每个格调的回调 |
| `beginBatch` `()` | 方法 | 开始一批要合成一步撤销的改动 |  |
| `endBatch` `()` | 方法 | 结束这一批（合进同一步） |  |
| `fogMask` `()` | 方法 | 迷雾可见性掩码（revealMask(values)）。没开迷雾 / 没盘面 ⇒ null（= 全都看得见，省一次掩码） |  |
| `givenBlocks` `(cell, mask)` | 方法 | 这一格的给定槽是不是这个掩码 | cell: 世界格号；mask: 掩码 |
| `coverSelection` `(has, opts = {})` | 方法 | 选区盖住的笼 / 区域 | has: 哪个族；opts: 选项 |
| `hasValueDomain` `()` | 方法 | 这一盘有没有**数独值域**（能填的数 / 候选）？判据就是子盘表 —— 值域是挂在子盘上的 （`Puzzle#grids` + 族注册表）。没有子盘的族（witx 这类「不填数」的题板）里， 落子 / 标候选都该是**空操作**：往 values 里塞一个没人解释的数字，只会让状态栏和画面开始胡说。 |  |
| `place` `(digit)` | 方法 | 落一个数（同数再落一次 = 清掉） | digit: 1~9 |
| `toggleMark` `(digit)` | 方法 | 切换某一格的候选 | digit: 1~9 |
| `toggleCenterMark` `(digit)` | 方法 | 切换中心候选（1~9 中那个大字） | digit: 1~9 |
| `clearCell` `()` | 方法 | 清除（Backspace / Del）：**分档擦**，一档一步 —— ① 自己填的数 → ② 笔记（候选 + 中注）→ ③ 图形标注（笔迹）→ ④ 底色。 用 delete 填入的数字时，不应同时删掉候选数。合理顺序为：先删填入数字，再次 del 时删除候选数， 再次 del 时删除图形标注，最后背景色。每格各按自己当前的状态取**最浅的那一档** 一档里该格的所有步骤同属一组 ⇒ 一次按键 = 一次撤销。 值这一档复用 `Kind.Value(..., 0)`：与"再按一次同数字清掉"是同一个操作码，老存档照旧能重放。 （多选里"有值的格清值、只涂了底色的格擦底色"），所以按一下不会把整格的标注一次抹平。 |  |
| `markTouches` `(cell)` | 方法 | 这一格上有没有标注落在触摸点上 | cell: 世界格号 |
| `noteGrids` `(scope)` | 方法 | 按范围一键标注 | scope: grid / all / box |
| `noteCells` `(scope)` | 方法 | 按范围一键标注 | scope: grid / all / box |
| `noteBoxCells` `()` | 方法 | 活动格所在的宫（世界格号数组；算不出来是空数组） | 判据与「同宫格高亮」同一份 |
| `digitBitsOf` `(grid)` | 方法 | 一块子盘的**数字位**（掩码 bit1..bit(digits)）—— 判断"这一格标过候选没有"时的那把尺子。 为什么单独一份：候选掩码是 64 位装得下 `1..62` 加「0」的符号位， 而一键标注只写**数字**。这个功能不包含字母，字母当作没有标⇒ 判定只看数字位， hi 段（bit32 起：W..Z / 符号「0」）一概不算。9×9 取 bit1..9、16×16 取 bit1..16（那里的 A..G 是数字）。 |  |
| `gridForCell` `(cell)` | 方法 | 一格同属多块子盘时，**一键标注**该拿哪一块算候选（世界格号 → 子盘号；-1 = 这块格没得标）。 为什么不能用 `gridOfCell`：那是"**最后声称者**"的单值口，重叠格上常常 落到一块 **1×1 标注盘**（`Get a digit` digits=3 / `Hints` digits=1）—— 拿它算候选就把玩家的 9×9 主盘压成 {1,2,3}。实测全库 252 份夹具里 4 份有重叠格、共 344 格会因此算错。 判据 = **候选集最大**（引擎约束单调：值域大的盘给出来的候选集必然**包含**值域小的那份）； 同大时依次比 ① 是活动子盘 ② `indices` 更多（主盘而非标注盘）③ 子盘号小。 两道闸： - `kind === 'other'`（没有约束表，算不出候选）**不当主盘**； - **只声明了 1 格的盘不当主盘**（`indices.length === 1`）：那种是玩家/题面的一格标注， 不是玩家在解的数独盘。xfq 是特殊构造，可以不标⇒ 那道盘是唯一的声称者时 这一格就没得标（返回 -1），四档全空、一键标注不动作。 ⚠️ **只给一键标注用**，别拿它替换 `activeGrid()`：后者是"最后活跃"的单值口径，状态栏 / 候选视图 / 解题器都按它走（改它等于全平台在重叠格上换盘，另开条目评估）。 |  |
| `fillAllCandidates` `(scope = 'grid', center = false)` | 方法 | 整盘填满候选 | scope: grid（当前子盘）/ all / box / auto（先宫后子盘） |
| `notePlan` `(cells, empty, gridIndex = -1, center = false)` | 方法 | 算一遍"这一档要写哪些格"（**不改任何数据**）：`{ masks, n }`，`masks[k] = -1` 表示这一格不动。 一处口径只写在这儿 —— `fillAllCandidates`（判这一档有没有活）与 `Kind.MarksAll` 的 apply（真写） 共用它，否则"算出来有活"与"写下去变没变"会各自漂。 `empty` = true：**只补空格** —— 已经有数字候选的格跳过，字母 / 符号笔记不算标过。 `empty` = false：**全量重写** —— 空格按引擎候选写，有值的格写 0（清掉残留）， 但**只动数字位**：`marks` 里 hi 段那些字母 / 符号笔记原样留着。 `center` = true：读写的掩码换成 `cmarks`（中注），其余口径不变。 |  |
| `autoSingles` `(seed = [])` | 方法 | 连锁填入可证成的唯一余数（裸单 + 隐性唯一；推不出来就停） | seed: 链条起点的世界格号数组 |
| `clearAllMarks` `(scope = 'grid')` | 方法 | 清掉整盘候选 | scope: grid（当前子盘）/ all |
| `trimConflictingMarks` `()` | 方法 | 删掉与已知数字冲突的候选 |  |
| `solvePlan` `()` | 方法 | 要填的格子：题目自带解就照抄（站点数据几乎都有，也最权威）；**只在没有解时**才 逐个子盘用引擎解一次（9×9 快路径 / 变种泛化引擎）。 "有解就不劳引擎"不是偷懒：变种盘上混着 Fillomino / Irregular 这类面板，引擎对它们 本来就没有可用的规则，硬解必然失败 —— 旧写法会因此把整条"按解铺满"一起报废 （现象：Sudokuvania 大盘按解铺满直接返回 false，一个格子都填不上）。 返回 Map(世界格号 → 数字)；解不出来返回 null（一个字节都不改）。 |  |
| `solveInto` `()` | 方法 | 按求解器的方案把这一格填上 |  |
| `fillSolution` `()` | 方法 | 把正解填到盘上 |  |
| `revealSolution` `()` | 方法 | 按题目给的解铺满整盘（变种页面时代的入口，等价于 fillSolution） |  |
| `selectionBox` `()` | 方法 | 选区包围盒（`{ minR, minC, maxR, maxC }`）；没有选区返回 null。 复制与粘贴都以它为基准：复制取它的宽高，粘贴落在**它的左上角**（`selectionAnchor()`）。 |  |
| `selectionAnchor` `()` | 方法 | 粘贴的落点 = 选区包围盒的左上角那一格（没有选区返回 -1） |  |
| `copyFragment` `()` | 方法 | 复制：把选区包成一份**片段**。没有选区返回 null。 三条口径：① 收选区的**包围盒**、只收**选中的那些格**（空着的选中格也留一条空记录 ⇒ 贴过去就是"清掉这格"）； ② 值只收**用户自己填的**（`userValues`）—— 题面给定数不是用户内容； ③ 标注只收**几何落在盒里**的（线段要求两端都在盒里），坐标一律相对盒的左上角。 |  |
| `copyMarksIn` `(box, cols, rows)` | 方法 | 把一块矩形里的候选复制进来 | box: 目标矩形；cols、rows: 宽高 |
| `pasteMask` `(kind, cell, cur, want)` | 方法 | 按掩码把内容粘进来 | kind: 内容种类；cell: 目标格；cur: 现状；want: 要粘的 |
| `applyCellRecord` `(cell, rec, fogMask, valueMask, direct = false)` | 方法 | 按一条格记录改盘 | cell: 目标格；rec: 记录；fogMask: 迷雾掩码；valueMask: 值域掩码；direct: 是否直写 |
| `pasteFragment` `(frag, anchor)` | 方法 | 把一段片段粘到指定落点 | frag: 片段对象；anchor: 落点格号 |
| `valueMask` `()` | 方法 | 值域掩码（角注 / 中注的筛选）—— 逐格绝对写与快照导入都要。 64 位掩码拆两段 ⇒ 返回 `{ lo, hi }`：`lo` 覆盖 bit 0..31、`hi` 覆盖 bit 32..63。 含族声明的「0」那一位（**在 hi 段**）：符号笔记也是用户标的，粘贴 / 导入时不该被筛掉。 ⚠️ 按**笔记值**枚举（`noteValues`，含值域外的字母与预留的符号位）：只枚举 1..16 会把字母笔记筛掉（字母的角注 / 中注也要做，复制 / 粘贴得带得走）。 @returns {{lo:number, hi:number}} |  |
| `progressSnapshot` `()` | 方法 | 整盘的**用户内容** → 一份快照模型。 三条口径：① 逐格记录**稀疏**（值 / 角注 / 中注 / 底色 / 候选染色全空的格不写）； ② 值只收**用户自己填的**（`userValues`）—— 题面给定数是题面；③ 标注**整份**收 （几何跨格，没有"这格该有什么"之说）。 不在这份快照里的：选区 / 计时 / 时间线（那是存档的事）、迷雾已开格（可见性是算出来的）。 |  |
| `applySnapshot` `(snap)` | 方法 | 装一份快照（回放用） | snap: 快照对象 |
| `seedSnapshot` `(snap)` | 方法 | 铺一份起点快照 | snap: 快照对象 |
| `seedSteps` `(steps, opts = {})` | 方法 | 铺一串起点步骤 | steps: 步骤数组 |
| `hasTrace` `()` | 方法 | 这一局有没有「沿线走」这条线（不是这一族 / 题面没有起点 ⇒ false：没有起点就走不动） |  |
| `traceNodeAt` `(clientX, clientY)` | 方法 | 指针位置 → 最近的可走节点 | clientX、clientY: 视口坐标 |
| `beginTrace` `()` | 方法 | 起手画线：一整次拖动 = 一次撤销（组在 endTrace() 收口，与「一整笔画笔」同一个口径） |  |
| `traceToNode` `(x, y)` | 方法 | 把线拖到某个节点 | x、y: 节点坐标 |
| `endTrace` `()` | 方法 | 收手：关掉这一次拖动的动作组（没在拖时是空操作） |  |
| `traceResetLine` `()` | 方法 | 擦掉整条线、回到起点（一步动作，可撤销） |  |
| `traceSteps` `()` | 方法 | 走了几步 / 是不是已经踩到终点（状态行用；不是这一族时 0 / false） |  |
| `traceEnded` `()` | 方法 | witx 回放是不是已经走完 |  |
| `syncTraceInk` `()` | 方法 | 把这条线交给渲染器的「用户落笔」那一层：引擎只认**世界坐标的折线 + 一个墨色** （`setUserLines`），不知道这是哪一族的什么线 —— 第二族借的就是这一层。 |  |
| `clearUserValues` `()` | 方法 | 清掉用户自己填的数（留给定） |  |
| `setColorTarget` `(target)` | 方法 | 换着色目标（哪一层吃这个颜色） | target: 目标名 |
| `paintColors` `(cells, colorIndex, target)` | 方法 | 给这批格上底色 | cells: 世界格号数组；colorIndex: 色号；target: 画在哪一层 |
| `paint` `(cells, colorIndex)` | 方法 | 给这批格上底色 | cells: 世界格号数组；colorIndex: 色号 |
| `paintSelection` `(colorIndex, target)` | 方法 | 给当前选区上底色 | colorIndex: 色号；target: 画在哪一层 |
| `markArg` `(shape, flip, opts)` | 方法 | 一条标注的参数该记什么 | shape: 形状码；flip: 是否翻转 |
| `ensureMarks` `()` | 方法 | 保证这一格的标注容器存在 | cell: 世界格号 |
| `markIndexOf` `(shape, a, b)` | 方法 | 标注的形状序号 | shape: 形状码；a、b: 尺寸参数 |
| `markShapeAt` `(shape, a, b)` | 方法 | 某个形状码配多大尺寸 | shape: 形状码；a、b: 尺寸参数 |
| `upsertMark` `(shape, a, b, arg)` | 方法 | 新增或更新一条标注 | shape、a、b: 形状与尺寸；arg: 标注参数 |
| `eraseMarkAt` `(point)` | 方法 | 擦掉落点上的标注 | point: 落点的世界坐标 |
| `removeMark` `(a, b)` | 方法 | 删掉指定的一条标注 | a、b: 标注的键 |
| `_dropMark`（私有） `(k)` | 方法 | 丢掉一条标注 | k: 标注的键 |
| `syncDrawings` `()` | 方法 | 标注表 → 渲染器（数组是共享引用，只有条数与"换了数组"这两件事要通知） |  |
| `pointIsEdge` `(point)` | 方法 | 这个点是不是落在边线上 | point: 世界坐标 |
| `tapMark` `(point)` | 方法 | 点一下标注（选中 / 触发它的动作） | point: 落点的世界坐标 |
| `tapMarkNear` `(wx, wy)` | 方法 | 按**世界坐标**点一下（已经知道在哪按的，但端点号还没定）—— 在 `TAP_RADIUS_CELL` / `TAP_RADIUS_BORDER` 里挑一个最近的节点，再交给 `tapMark()`。 没有节点落在容差内 ⇒ 什么都不做（返回 `false`）。这就是"点在盘面空白处不算一次点击"。 |  |
| `hoverMarkDot` `(point)` | 方法 | **悬停淡灰点**（鼠标移动到锚点附近时，应当画淡一半的灰点引导用户移动光标过去落笔）。 与 `markPreviewDot()` 的区别只有一个：`faint: true` —— 它是**提示**（"这儿能起笔"）， 不是"这一笔已经定在这儿"。两条管线把 `markPreview` 那个色的 **alpha 乘 0.5** 画它。 @param {object} g @param {number} point 半格晶格上的格点号（`markTargetAt()` 算好的锚点） |  |
| `quickEraseAt` `(wx, wy)` | 方法 | **右键快速擦除**（绘制档）：先按**点击范围**擦形状，再按**精确判据**擦线条。 右键点击改为快速擦除形状（复用点击范围判定）和线条（用精准判定）。先擦形状再擦线条。 两趟分开的理由：形状是"点在它身上"（复用点击那套 1/3 / 1/4 格容差，`tapMarkNear` 同一份）， 线条是"指针真的经过它"（`markHitExact`，与橡皮拖动同一条口径）。一趟里先让形状赢 —— 同一位置既压着形状又压着线时，用户想擦的多半是那个看得见的形状。 ⚠️ 两趟**都要落在同一个动作组**里（调用方开组）⇒ 一次撤销全回来。 @param {object} g @param {number} wx 指针世界坐标 x（格，未吸附） @param {number} wy 同上 y @returns {number} 擦掉几条（0 = 什么都没擦） |  |
| `commitMark` `(shape, a, b, next, flip, opts)` | 方法 | 把这条标注落进时间线（成为一步可撤销的改动） | shape、a、b: 形状与尺寸；next: 新值；flip: 是否翻转 |
| `beginMark` `(tapPoint, centerPoint)` | 方法 | 起笔（标注手势开始） | tapPoint、centerPoint: 起点的触摸点与格心 |
| `markDragTo` `(point)` | 方法 | 笔画拖到这儿 | point: 落点的世界坐标 |
| `endMark` `()` | 方法 | 收笔（标注手势结束） |  |
| `beginFrame` `(anchorPoint, tapPoint, pointer)` | 方法 | 起一个外框（框选手势开始） | anchorPoint: 起点；tapPoint: 触摸点 |
| `frameDragTo` `(wx, wy)` | 方法 | 外框拖到这儿 | wx、wy: 落点的世界坐标 |
| `markPreviewDot` `(point)` | 方法 | **灰点引导**（`grid.gen-select`）：还没离开起点时，在落笔 / 刚落完一段的**新起点**那个节点上 画一个灰色圆点（`{ a, b: -1 }`； 它不走 `frameDragTo()`：「简化」档在那里会按指针位置把锚点往后吸半格，而按下那一刻指针还在 起笔点上、没有"拖动方向"可判 —— 那一下不该吸。灰线仍然只由 `frameDragTo()` 推。 |  |
| `endFrame` `()` | 方法 | 外框收笔 |  |
| `dropFrameTap` `()` | 方法 | 外框只点了一下（当成"选中这一格"） | at: 落点的世界坐标 |
| `beginInkErase` `()` | 方法 | 起一次擦墨手势 | tapPoint、centerPoint: 起点的触摸点与格心 |
| `endInkErase` `()` | 方法 | 收一次擦墨手势 |  |
| `dropInkGesture` `()` | 方法 | 中断当前墨迹手势（丢掉没落笔的那一段） |  |
| `eraseInk` `(point)` | 方法 | 擦掉这一片墨迹 | point: 落点的世界坐标 |
| `eraseInkAt` `(wx, wy, pad)` | 方法 | **橡皮的精确擦除**（用指针坐标精确经过线段或形状所在矩形）：`wx / wy` 是指针的 **世界坐标**（格，未吸附），擦掉一切"指针真的经过"的标注，返回擦掉几条。 判据走 `markHitExact()`（按节点几何，`pad = edgeStrip`），不再是老的"指针 → 整格 / 整条边"。 ⚠️ 它**不改** `markHitByPoint()`：那一份是点击轮转 / Backspace / `markTouches` 的粗粒度口径。 |  |
| `restart` `(elapsedMs = 0)` | 方法 | 重开这一局（计时归零） | elapsedMs: 已用的毫秒数 |
| `flashCells` `(cells)` | 方法 | 闪一下这批格（提示用，不改数据） | cells: 世界格号数组 |
| `cancelStep` `(gone)` | 方法 | 撤掉刚做的那一步（返回是否真撤了） | gone: 要撤的步骤 |
| `valueSnapshot` `()` | 方法 | 值快照（撤销前拿来比对的那两份） |  |
| `undo` `()` | 方法 | 撤销上一步（回放中不让撤） |  |
| `redo` `()` | 方法 | 重做刚撤销的那一步（回放中不让重做） |  |
| `splashRedone` `(before)` | 方法 | 重做时的溅射动画 | before: 重做前的状态 |
| `undoToFirstMistake` `(isWrong)` | 方法 | 一路撤到**首次**填错之前（不是最近一次） | isWrong: 判某一格是不是错 |
| `canUndo` | getter | 还有没有可撤销的步骤 |  |
| `canRedo` | getter | 还有没有可重做的步骤 |  |
| `revealRange` `(range, before)` | 方法 | 按范围揭开迷雾 | range: 范围；before: 揭开前的状态 |
| `afterTimeTravel` `()` | 方法 | 时间旅行之后的收尾（整盘重刷，或只重算选区与候选） |  |
| `replaying` | getter | 是不是正在放回放 |  |
| `enterReplay` `(log)` | 方法 | 进入回放模式 | log: 操作日志 |
| `seekReplay` `(step)` | 方法 | 跳到回放的某一步 | step: 步号 |
| `replayChangedCell` `(step)` | 方法 | 回放到这一步改的是哪一格 | step: 步号 |
| `markCellOf` `(packed)` | 方法 | 某一格上那条标注的编号 | packed: 打包后的标注坐标 |
| `exitReplay` `()` | 方法 | 退出回放，回到自己那一步 |  |
| `replayInfo` `()` | 方法 | 回放的当前位置与分组读数（没在回放给 null） |  |
| `replayGroupStart` `(i)` | 方法 | 第 i 组回放的起始步 | i: 组号 |
| `replayGroupMs` `(i)` | 方法 | 第 i 组回放落在第几毫秒 | i: 组号 |
| `resize` `(width, height)` | 方法 | 改画布尺寸并重画 | width: 像素；height: 像素 |
| `surfaceOfNow` `()` | 方法 | 取当前在画的视图面（没注入 / 返回 null 就给 null，调用方走 2D 那条老路） |  |
| `resetView` `()` | 方法 | 取景复位（1× = 9×9 窗口 + 居中）—— 一帧落终态。 ⚠️ **全屏管线（`gl-exp`）开着时落到它那一条**：视图面上**没有** `resetView` 这一档（它是 2D 的 1× 原语）， 而 2D 那台此刻一帧都不画 ⇒ 照旧调 `this.renderer.resetView()` 等于按了没反应（袋里是空操作）。 gl 侧语义最近的是 `fitBoard()`（"整盘装进可用区"）：1× 本来就是 9 格宽那一档—— 9×9 的盘上两者都是"整盘居中、倍率 ≈ 1"。 |  |
| `fitAll` `()` | 方法 | 显示整个题板（C15）：按**内容包围盒**适屏 + 居中 —— 1× 现在是 9×9 窗口，所以"看全盘"得单独一条路 |  |
| `fitBoard` `()` | 方法 | 适应当前盘面（C15）：缩放到显示**选区覆盖到的所有子盘**的范围并居中，与 fitAll（按内容包围盒适屏）区分 |  |
| `revealCell` `(cell)` | 方法 | 把某一格揭开（迷雾） | cell: 世界格号 |
| `cellScreenRect` `(cell)` | 方法 | 某一格在屏幕上的矩形 | cell: 世界格号 |
| `cellPxNow` `()` | 方法 | **一格在屏幕上有多宽**（CSS 像素）。Boss 格的"太小就不弹悬停提示"按它乘字号算—— 世界格大小说明不了"看不看得出来"，屏幕像素才算数： 同一张盘 1× 与缩到 15% 之间差 8 倍。取不到视图 ⇒ `0`（调用方按"量不到"处理）。 |  |
| `zoomTo` `(zoom, cx, cy)` | 方法 | 缩放到指定比例 | zoom: 比例；cx、cy: 围绕的点 |
| `zoomBy` `(factor, cx, cy)` | 方法 | 按倍率缩放 | factor: 倍率；cx、cy: 围绕的点 |
| `panBy` `(dx, dy)` | 方法 | 平移一段 | dx、dy: 位移 |
| `setFog` `(on)` | 方法 | 开 / 关迷雾（只影响画不画，数据一格不少） | on: 布尔 |
| `toggleFog` `()` | 方法 | 迷雾开 / 关 切换一次 |  |
| `setFogMotion` `(mode)` | 方法 | 换迷雾的动效档 | mode: 动效档名 |
| `withoutFogExit` `(fn)` | 方法 | **题板载入期间关掉迷雾消散动画**（飞散 / 侵蚀），载入完自动放回用户那一档。 为什么这是"载入的标准流程"而不是某个面板的事：一次载入会**一口气点亮成百上千格** （实测：导入 300 格填数 ⇒ 1670 格雾散开），而这些格不是"玩家在这一格落子"引起的 —— 可渲染侧的判据只有 `fogTrigger >= 0`（`syncFogMask()` / `fogFrame()`），那个格号是 **上一次落子留下的**、载入这一趟没人清。于是按飞散 / 侵蚀档铺上千块消散块， 屏幕上就是一片雾在乱飞。载入（`load` / `applyRecord` / `applySnapshot` / `seedSnapshot`） 都是"一上来就是这一态"，本来就**不该演消散**，所以压到 `fade` 档（原地渐隐）。 ⚠️ **还原必须晚一帧**：雾的补间是在**画那一帧**时建的（gl 侧 `syncFogMask()` / 2D 侧 `fogFrame()`），载入这一段同步代码跑完时它还没读到 `fogMotion`。当场还原的话那一帧读到的 又是用户那一档，消散照演（实测：包了 `try/finally` 也还是 `motion: "erode"`）。 所以这里只在**渲染时是 `fade`**，落完帧再放回去。 ⚠️ 关的是**消散形态**不是补间本身：雾照旧按 `FOG_FADE_MS` 渐隐，只是不铺飞散 / 侵蚀块。 @param {Function} fn 载入那一段 @returns 载入那一段的返回值 |  |
| `setFogStyle` `(style)` | 方法 | 换迷雾的样式档 | style: 样式档名 |
| `setShowGrid` `(on)` | 方法 | 开关网格线 | on: 布尔 |
| `setGridInGrids` `(on)` | 方法 | 开关子盘内的细网格 | on: 布尔 |
| `setDashedGrid` `(on)` | 方法 | 开关网格虚线 | on: 布尔 |
| `setGridChecker` `(on)` | 方法 | 开关棋盘格底色 | on: 布尔 |
| `setBoardBackdrop` `(on)` | 方法 | 开关纸面外框 | on: 布尔 |
| `setHideUserInput` `(on)` | 方法 | 开关用户填的数 | on: 布尔 |
| `setHideCandidates` `(on)` | 方法 | 开关候选显示 | on: 布尔 |
| `setHideDeco` `(on)` | 方法 | 开关装饰层 | on: 布尔 |
| `setHideCellColors` `(on)` | 方法 | 开关底色层 | on: 布尔 |
| `setHighlightPeers` `(on)` | 方法 | 开关同行同列提示线 | on: 布尔 |
| `setHighlightPeerLine` `(on)` | 方法 | 开关同行同列的提示线 | on: 布尔 |
| `setHighlightPeerBox` `(on)` | 方法 | 开关同宫高亮 | on: 布尔 |
| `setHighlightSame` `(on)` | 方法 | 开关相同数字高亮 | on: 布尔 |
| `setHighlightConflictCands` `(on)` | 方法 | 开关冲突候选标红 | on: 布尔 |
| `setHighlightSubsetCands` `(on)` | 方法 | 数对/数组（裸子集）排除提示（土黄那一档）：独立开关，跟「冲突候选」同类"怎么看"。 |  |
| `setAnimations` `(on)` | 方法 | 开关动画 | on: 布尔 |
| `setOutlinesOnDigits` `(on)` | 方法 | 开关数字外描边 | on: 布尔 |
| `setDecoTextOutline` `(on)` | 方法 | 开关装饰文字描边 | on: 布尔 |
| `setEmojiOutline` `(on)` | 方法 | 开关 emoji 描边 | on: 布尔 |
| `setRenderMode` `(mode)` | 方法 | 换渲染模式档 | mode: 模式名 |
| `setPerfBoost` `(on)` | 方法 | 开关性能优先那一档 | on: 布尔 |
| `setZoomEasing` `(on)` | 方法 | 开关缩放缓动 | on: 布尔 |
| `setDarkEnhance` `(on)` | 方法 | 开关暗色增强 | on: 布尔 |
| `setPixelGrain` `(css)` | 方法 | 设颗粒感强度 | css: CSS 像素值 |
| `setTextFont` `(font, weight, fit, stripEmojiPresentation)` | 方法 | 换字体 | font: 字体栈；weight: 字重；fit: 是否自适应；stripEmojiPresentation: 是否去掉 emoji 呈现 |
| `setTheme` `(theme)` | 方法 | 换主题 | theme: 主题名 |
| `toggleTheme` `()` | 方法 | 切到套主题，返回新主题名 |  |
| `rebuildWitxModel` `()` | 方法 | 第二族（witx）的盘面模型把颜色**烘死在指令里**—— 换主题就得重建一份， 否则暗色主题下还挂着浅色那套墨（白底上的黑线在暗底上几乎看不见）。重建时**视图留住**： 换主题不该把缩放 / 平移复位（`setPuzzle` 会把 state 清回 1/0，所以先存后铺）。 不是这一族就什么都不做（返回 false，调用方照旧走 refresh()）。 |  |
| `pos` `(index)` | 方法 | 某一格的世界坐标 | index: 世界格号 |
| `digitQuota` `()` | 方法 | 数字 pad 的"剩余数量"角标按什么算（C7）：当前子盘里每个数字该出现几次 = 一行（/ 单元）的格数； **0 = 当前区域不是宫格盘，别显示计数**（数字输入 pad 的剩余数量需要适配非标宫格（非宫格区域 不显示））。 |  |
| `currentString` `()` | 方法 | 选区所在子盘的盘面字符串（交给 Worker 校验 / 求解） |  |
| `puzzleString` | getter | 把当前盘面编成一行题面字符串 |  |
| `fogOn` | getter | 迷雾开着没 |  |
| `showGrid` | getter | 网格线开着没 |  |
| `dashedGrid` | getter | 网格线是不是虚线 |  |
| `gridChecker` | getter | 棋盘格底色开着没 |  |
| `backdropOn` | getter | 纸面外框开着没 |  |
| `outlinesOnDigits` | getter | 数字外描边开着没 |  |
| `decoTextOutline` | getter | 装饰文字描边开着没 |  |
| `emojiOutline` | getter | emoji 描边开着没 |  |
| `selectedDigits` `()` | 方法 | 选中格所在子盘的候选（数字数组，给状态栏用） |  |
| `progress` `()` | 方法 | 解题进度 `{ done, total }`（D4 的「最近游玩」与暂停遮罩共用一个口径）： `total` = **该填的格**、`done` = 其中已经有数的格数。 「该填的格」按这个次序认：① 给定数不算（那是题面给的）；② 题目自带正解 ⇒ **正解里非 0 的那些格** （世界盘上大片格子本来就不该有值 —— 45×42 的 Sudokoid 1 有 1890 格，正解只覆盖 1070 格）； ③ 没正解 ⇒ 剩下全部（老口径）。 第二族（witx）不填数 ⇒ `{ 0, 0 }`（调用方据此把进度整块收起来）。 |  |
| `isComplete` `()` | 方法 | 整盘填完了没 |  |
| `attachSolver` `(client, why = '')` | 方法 | 挂上求解 Worker | client: Worker 客户端；why: 为什么要挂（日志用） |
| `ensureSolver` `()` | 方法 | 拿到求解器（没有就按工厂造一个） |  |
| `gridRequest` `(gridIndex, opts = {})` | 方法 | 向 Worker 发一条求解请求 | opts: 请求参数 |
| `solveGrid` `(gridIndex)` | 方法 | 让求解器解一个子盘 | gridIndex: 子盘序号 |
| `rateGrid` `(gridIndex, opts = {})` | 方法 | 给一个子盘评难度 | gridIndex: 子盘序号；opts: 选项 |
| `practice` `(opts = {})` | 方法 | 生成一道练习（后台线程里挖洞 + 逐题自检） | opts: 练习选项（难度 / 尺寸等） |
| `info` `(lang)` | 方法 | 这一局的读数摘要（文案语言可指定） | lang: zh / en，省略按当前界面语言 |

## 2. 怎么重跑 / 改哪儿

- 这一份由仓库里的生成器从源码静态扫描产出，**手改会在体检里判红**。
- 缺描述 / 描述与签名对不上，都在生成器那一侧修，不在这里改。

```stats
对外 34 键 · 232 实例成员
```
