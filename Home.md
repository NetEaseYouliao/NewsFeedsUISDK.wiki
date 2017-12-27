## SDK概述

网易有料NewsFeedsUISDK为移动应用提供内容智能分发功能，在NewsFeedsUISDK数据层SDK的基础上，方便第三方应用快速的集成并实现信息流各个页面的开发。SDK兼容iOS 9.0+。

在使用NewsFeedsUISDK的前提要同时导入NewsFeedsSDK。

NewsFeedsUISDK提供的功能如下：

- 信息流首页视图
- 文章详情页视图
- 图集浏览页面
- 视频浏览页面
- 文章图片浏览页面
- 信息流入口

接入的模式有两种：
- 快速集成信息流

    > 信息流的基本功能包含信息流主页、文章类新闻展示页、图集类新闻展示页等，若用户选择快速集成方式，则使用UI SDK提供的所有默认页面。
- 自定义集成信息流

    > 用户可以根据UI SDK提供的回调，自定义交互逻辑。例如，点击新闻列表后的目标调转页面、点击相关推荐后的目标调转页面等等。

---

## SDK类说明

网易有料NewsFeedsUISDK主要提供了以下的类：

- `NewsFeedsUISDK` 整个SDK的主入口，单例，主要提供创建信息流首页视图、创建新闻详情视图、创建图集浏览页面、创建文章详情图片浏览页面实例、创建信息流入口实例。提供的五种UI，实例创建必须通过该接口生成。
- `NFeedsView`信息流首页视图类和`NFeedsViewDelegate`相关的回调接口
- `NFArticleDetailView`文章详情的视图和`NFArticleDetailViewDelegate`相关的回调接口
- `NFPicSetGalleryViewController`图集页面和`NFPicSetGalleryDelegate`相关的回调接口
- `NFVideoBrowserViewController`视频浏览页面和`NFVideoBrowserDelegate`相关的回调接口
- `NFArticleGalleryViewController`新闻详情的图片浏览页面和`NFArticleGalleryDelegate`相关的回调接口
- `UIViewController<NFChannelControllerProtocol>`信息流小入口和`NFChannelControllerDelegate`相关的回调接口