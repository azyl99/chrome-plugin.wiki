## 微博自动转发评论插件使用说明
### 1.下载
 - [chrome浏览器](https://www.baidu.com/s?ie=UTF-8&wd=chrome%E6%B5%8F%E8%A7%88%E5%99%A8)。其他浏览器比如360浏览器可能也可以，没有测试过。
 - 插件 [_My_Weibo.crx](_My_Weibo/_My_Weibo.crx)。我的浏览器会提示危险文件，不用理会它，点继续下载。

### 2.加载插件
使用chrome浏览器访问地址`chrome://extensions/`，把刚才下载下来的 `_My_Weibo.crx` 拖进这个页面，确认加载后右上角会出现插件图标，如图：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/_My_Weibo/images/plugin.png"/> </div>
 
### 3.打开微博并登录微博帐号，才可以进行下面的操作
#### 3.1. 评论/转发微博：
点进需要操作的微博的页面（[微博页面示例](https://weibo.com/6049590367/Gfm4rkBZG?from=page_1005056049590367_profile&wvr=6&mod=weibotime&type=comment#_rnd1525616939958)）,然后点击右上角的插件，设置评论内容、评论次数和间隔，就可以评论/转发了。

如果不知道怎么点进单条微博的界面，可以从个人主页点击那条微博的时间进入，如图所示：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/_My_Weibo/images/to_single_page.png"/> </div>

#### 3.2. 回复评论：
在点进需要操作的微博的页面之后，再点击需要回复的评论，展开到出现评论框为止，然后就可以使用插件回复评论了，如图：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/_My_Weibo/images/reply.png"/> </div>

### 4. 截图
以下为数量为20条，间隔为1毫秒的评论截图（间隔时间过短，微博服务器的处理顺序不严格，所以是乱序）：
<div align='center'> <img src="https://raw.githubusercontent.com/wiki/azyl99/chrome-plugin/_My_Weibo/images/excample.png"/> </div>

### 5. 其他说明
 - 为了避开微博的十分钟之内不能发布相同内容的限制，评论的内容后面会自动加上数字序号
 - 短时间内大量操作，比如1秒钟内发二三十条评论，这个微博号会被限制，需要手动解除限制。不过正确回答两个好友头像和id的对应关系就可以立马解除限制，所以不用担心。
 - 如果懒得总是手动解除帐号限制，那么把时间间隔设置久一点。
 - 使用过程中如果出现问题，请F12打开浏览器控制台console，**重现错误并截图**，然后把截图报issue，或者直接私信我微博