## 插件使用说明
### 1.下载
 - [chrome浏览器](https://www.baidu.com/s?ie=UTF-8&wd=chrome%E6%B5%8F%E8%A7%88%E5%99%A8)。其他浏览器比如360浏览器可能也可以，没有测试过。
 - 插件 [_My_Weibo.crx](_My_Weibo.crx)。我的浏览器会提示危险文件，不用理会它，点继续下载。

### 2.加载插件
使用chrome浏览器访问地址`chrome://extensions/`，把刚才下载下来的 `_My_Weibo.crx` 拖进这个页面，确认加载后右上角会出现插件图标，如图：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/images/plugin.png"/> </div>
 
### 3.打开微博并登录微博帐号，才可以进行下面的操作
#### 3.1. 评论/转发微博：
需要点进**某个人的主页**（[个人主页示例](https://weibo.com/u/6049590367?from=myfollow_all&is_all=1#1525616737318)），再点击那条微博的评论图标使这条微博在当前页面展开，如图：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/images/comment.png"/> </div>

最后点击右上角的插件，设置评论内容和评论间隔，就可以评论/转发了

官方吐槽：为什么要搞那么麻烦呢？因为一开始没有想要添加回复功能，所以直接在个人主页上进行，然后写完代码就懒得改了٩(๑´3｀๑)۶

#### 3.2. 回复评论：
需要点进**评论所在的微博的页面**（[微博页面示例](https://weibo.com/6049590367/Gfm4rkBZG?from=page_1005056049590367_profile&wvr=6&mod=weibotime&type=comment#_rnd1525616939958)），再点击需要回复的评论，展开到出现评论框为止，如图：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/images/reply.png"/> </div>

最后点击右上角的插件，设置评论内容和评论间隔，就可以回复了

### 4. 截图
以下为数量为20条，间隔为1毫秒的评论截图（间隔时间过短，微博服务器的处理顺序不严格，所以是乱序）：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/images/excample.png"/> </div>

### 5. 其他说明
 - 短时间内大量操作微博号会被限制，需要手动解除限制。正确回答两个好友头像和id的对应关系就可以即时解除限制，所以不用担心被封号。
 - 如果懒得总是手动解除帐号限制，那么请把时间间隔设置久一点。
 - 使用过程中如果出现问题，请F12打开浏览器控制台console，然后**把错误截图**（不然不知道怎么处理）报issue，或者直接私信我微博