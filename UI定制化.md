### 简介

为了信息流的界面风格能与集成有料UI SDK 的 APP 能够整体统一，有料SDK 提供了简洁的 UI 和功能自定义配置选项。对于配置分为全局配置和局部配置，局部配置的优先级高于全局配置，配置选项接口名为 NNFCustomConfigure，对于配置针对每个页面做了功能配置和UI配置的区分。

- 数据SDK配置

  功能配置参数在`NFDataFuncOption`中。

- 新闻详情页

  功能配置参数在`NFArticleFuncOption`中，UI样式配置参数在`NFArticleUIOption`中。

- 频道头部

  功能配置参数在`NFChannelFuncOption`中，UI样式配置参数在`NFChannelUIOption`中。

- 信息流首页

  功能配置参数在`NFFeedsFuncOption`中，UI样式配置参数在`NFFeedsUIOption`中。

开发者可在初始化 SDK 时做配置或者在运行时任意时候修改配置，当需要与 SDK 提供的默认界面不一样表现的地方，就修改对应的项，否则不赋值即可，界面会保留默认表现。修改各设置项后，都需要等到下次进入信息流界面才会看到相应的更改。

### 相关定制属性详解

#### 数据SDK

| 参数名                 | 类型             | 参数说明                                   | 取值说明                           |
| ------------------- | -------------- | -------------------------------------- | ------------------------------ |
| maxCacheNum         | NSInteger      | 最大缓存新闻摘要条数，即信息流页面获取缓存后展示的最大数目          | 取值范围10-100<sup>[[1]](#1)</sup> |
| autoRefreshInterval | NSTimeInterval | 每个频道自动刷新间隔，即当前时间与上次刷新时间间隔超过该值就刷新，用秒表示。 | 默认值是 60 * 60，0代表从不自动刷新。        |

*注意：*

数据sdk属性请在sdk初始化后立即配置，本次运行中不得更改。

#### 新闻详情页

- **功能自定义**

| 参数名         | 类型                 | 参数说明          | 取值说明                                     |
| ----------- | ------------------ | ------------- | ---------------------------------------- |
| showRelated | BOOL               | 文章详情内是否显示相关推荐 | 默认显示：YES，隐藏：NO                           |
| platforms   | NSArray<NSNumber>* | 支持社交平台的枚举类型   | NFSharePlatform：NFSharePlatformWXSession(微信好友)          NFSharePlatformWXTimeline (微信朋友圈) |

- **UI自定义**

| 参数名                          | 类型               | 参数说明                                   | 取值说明                                     |
| ---------------------------- | ---------------- | -------------------------------------- | ---------------------------------------- |
| navBackgroundColor           | uint32_t         | navigationbar颜色                        | 颜色值 <sup>[[2]](#2)</sup>                 |
| navBottomLineColor           | uint32_t         | navigationbar阴影颜色                      | 颜色值                                      |
| navTintColor                 | uint32_t         | navigationbar title文字颜色                | 颜色值                                      |
| navBackButtonImage           | UIImage*         | navigationbar返回按钮图片                    |                                          |
| navBackButtonHighlightImage  | UIImage*         | navigationbar返回按钮高亮图片                  |                                          |
| navShareButtonImage          | UIImage*         | navigationbar分享图片                      |                                          |
| navShareButtonHighlightImage | UIImage*         | navigationbar分享高亮图片                    |                                          |
| navType                      | NFArticleNavType | 新闻页NavigationBar显示类型                   | NFArticleNavType: NFArticleNavTypeSource(显示新闻来源，默认值), NFArticleNavTypeTitle(显示新闻标题),            NFArticleNavTypeCustom(自定义文字),        NFArticleNavTypeNone(不显示) |
| customNavTitle               | NSString*        | 如果navType=NFArticleNavTypeCustom时显示的文字 |                                          |
| backgroundColor              | uint32_t         | 正文背景颜色                                 | 颜色值                                      |
| titleColor                   | uint32_t         | 正文标题颜色                                 | 颜色值                                      |
| sourceTextColor              | uint32_t         | 文章来源颜色                                 | 颜色值                                      |
| timeTextColor                | uint32_t         | 文章发布时间颜色                               | 颜色值                                      |
| separatorColor               | uint32_t         | 标题和正文分割线颜色                             | 颜色值                                      |
| articleTextColor             | uint32_t         | 正文字体颜色                                 | 颜色值                                      |
| articleTextSize              | CGFloat          | 正文字体大小                                 |                                          |
| paragraphIndent              | CGFloat          | 正文段落缩进                                 | 可选值0，1，2。默认0                             |
| paragraphSpace               | CGFloat          | 正文段落间距                                 | 可选值1.5，2，2.5。默认2。                        |
| lineSpace                    | CGFloat          | 正文行间距                                  | 可选值1.2，1.5，2。默认1.5。                      |
| imagePlaceholderColor        | uint32_t         | 正文图片占位符背景色                             | 颜色值                                      |
| relatedUIOption              | NFFeedsUIOption  | 正文推荐相关设置                               | 请参考信息流配置                                 |

#### 频道头部

- **功能自定义**

| 参数名              | 类型        | 参数说明          | 取值说明              |
| ---------------- | --------- | ------------- | ----------------- |
| defaultChannelID | NSString* | 一键集成默认进入的频道ID | 默认进入切换到第一个        |
| slidable         | BOOL      | 频道是否可以滑动切换    | 默认可滑动：YES，不可滑动：NO |

- **UI自定义**

| 参数名                    | 类型       | 参数说明       | 取值说明          |
| ---------------------- | -------- | ---------- | ------------- |
| backgroundColor        | uint32_t | 频道条目背景色    | 颜色值           |
| normalTitleColor       | uint32_t | 未选中状态下标题颜色 | 颜色值           |
| selectedTitleColor     | uint32_t | 选中状态下标题颜色  | 颜色值           |
| selectedIndicatorColor | uint32_t | 选中状态下指示器颜色 | 颜色值           |
| showBottomLine         | BOOL     | 是否展示底部分割线  | 默认显示YES，隐藏：NO |
| bottomLineColor        | uint32_t | 底部分割线颜色    | 颜色值           |

#### 信息流首页

- **功能自定义**

| 参数名          | 类型                   | 参数说明                 | 取值说明                                     |
| :----------- | :------------------- | :------------------- | :--------------------------------------- |
| thumbMode    | NFFeedsOptionThumMod | 当前信息列表页每个cell的图片显示模式 | NFFeedsOptionThumModNone(无图)、 NFFeedsOptionThumModSingle(单图)、 NFFeedsOptionThumModNormal(按照新闻摘要的图片数显示, 默认值) |
| refreshCount | NSInteger            | 每次下拉刷新请求的条数          | 范围5-30， 默认值10                            |

- **UI自定义**

| 参数名                           | 类型        | 参数说明           |           取值说明            |
| :---------------------------- | :-------- | :------------- | :-----------------------: |
| backgroundColor               | uint32_t  | 信息流背景色         |            颜色值            |
| cellBackgroundColor           | uint32_t  | 单条新闻cell的背景色   |            颜色值            |
| highlightCellBackgroundColor  | uint32_t  | 点击新闻cell的高亮背景色 |            颜色值            |
| cellTitleColor                | uint32_t  | 新闻cell的标题字体颜色  |            颜色值            |
| cellTitleSize                 | CGFloat   | 新闻cell的标题字号大小  |        可取值14，16，18        |
| sourceTextColor               | uint32_t  | 新闻cell的来源字体颜色  |            颜色值            |
| showSeparator                 | BOOL      | 是否显示信息流列表分割线   |      默认显示：YES，隐藏：NO       |
| separatorColor                | uint32_t  | 信息流列表分割线颜色     | 如果showSeparator=NO，该值不起作用 |
| lastReadBackgroundColor       | uint32_t  | 上次已读信息提示背景色    |            颜色值            |
| lastReadBorderColor           | uint32_t  | 上次已读信息提示边框色    |            颜色值            |
| lastReadTextColor             | uint32_t  | 上次已读信息提示字体颜色   |            颜色值            |
| pullingText                   | NSString* | 下拉刷新控件一般状态文字   |         默认值"下拉刷新"         |
| releaseToRefreshText          | NSString* | 下拉刷新控件松开状态文字   |         默认值"松开刷新"         |
| loadingText                   | NSString* | 下拉刷新控件加载中状态文字  |         默认值"加载中"          |
| refreshTextColor              | uint32_t  | 下拉刷新控件的字体颜色    |            颜色值            |
| refreshSuccessBackgroundColor | uint32_t  | 刷新成功后提示控件背景色   |            颜色值            |
| refreshSuccessTextColor       | uint32_t  | 刷新成功后提示控件字体颜色  |            颜色值            |
| loadMoreText                  | NSString* | 加载更多控件正在加载文字   |        默认值"正在载入更多"        |
| loadMoreTextColor             | uint32_t  | 加载更多控件字体颜色     |            颜色值            |
| noMoreTextColor               | uint32_t  | 没有更多控件字体颜色     |            颜色值            |

*注释：*

1. <p name="1">保证使用取值范围内的值来配置UI，超出范围部分会导致UI显示出错。</p>

2. <p name="2">iOS颜色值为32位无符号整型，使用时直接传入16进制颜色值即可，比如`color = 0xffffff`.<p>