# 这是一篇关于PixiC登录信息配置的文章



## 关于cookie的获取

**关于Selenium获取cookie or 用户自定义cookie**

**以下两种配置方式都需要注意的是**：

+ 获取cookie后，浏览器中的Pixiv账号不要退出
+ 不想配置Selenium相关部分可使用`ORIGI_COOKIE_LIST`

---

### `COOKIE_UPDATE_ENABLED`：控制是否启动`Selenium`更新本地`cookie `

**配置及作用**：

+ **第一次运行`PixiC`或需要更新`cookie`**时将其设置为`True`，`PixiC`会将`Chrome`上登录`pixiv`账号的`cookie`持久化到本地；
+ 当设置为`False`时会读取本地持久化的`cookie`文件

</br>

**分析**：

用这种方式获取的`cookie`，在服务器上可以连续使用三个月甚至更多，而无需进行`cookie`的更新；

但需要配置`Chrome`浏览器用户数据目录`PRO_DIR`、与`Chrome`浏览器对应版本的`chromedriver`以及更新`cookie`的时候需要关闭`Chrome`浏览器。

</br></br>

### `ORIGI_COOKIE_LIST`：用户自定义cookie池

**配置及作用**：

+ 优先级比`COOKIE_UPDATE_ENABLED`高
  
+ 列表格式，形如：[‘cookie1’, '']，可以配置单个或者多个 (建议单个)
  配置多个`cookie`时，若不指定`user_id`，则会从配置的`cookie`中随机选取一个进行获取`user_id`

+ `ORIGI_COOKIE_LIST`内的`cookie1`、`cookie2`替换为`Chrome`浏览器上登录的`pixiv`账号的`cookie`即可 (以`Chrome`为例)

+ 从开发者工具中获取`cookie`：打开`https://www.pixiv.net/`，按下`f12`，按下`Ctrl + R`刷新网页；
  在`DevTools`左侧列表中找到`name`为`pixiv.net`的包，点击之后在右侧详细页面中找到`Request Headers`，右击`cookie`项选择`copy value`；
  将复制的`cookie`粘贴到`ORIGI_COOKIE_LIST`；

  ```python
  ORIGI_COOKIE_LIST = [
      '_octo=GH1.1.2122347011.1615467808;xxxx以下省略',
  ]
  ```

</br>

**分析**：

用这种方式操作起来非常快，适合不想配置Selenium相关部分的用户；

但是要注意cookie的时效性，该方法配置的cookie时效性尚未验证



## 几种常见场景的config文件配置

假设：

+ 用户user_id为123456
+ 关注用户作品路径为`D:\follwing`
+ 收藏作品路径为`D:\bookmark`
+ 



以下仅部分关键配置

1. 仅下载自己的pixiv收藏作品 / pixiv关注画师作品 / 收藏+关注（不需要数据存储到数据库）

```python
# 仅下载自己的pixiv收藏作品
USER_ID = "123456"
PIXIV_CRAWLER_ENABLED = False 
PIXIV_BOOKMARK_ENABLED = True
PIXIV_API_ENABLED = False
DB_ENABLE = False

# 仅下载自己的pixiv关注画师作品
USER_ID = "123456"
PIXIV_CRAWLER_ENABLED = True 
PIXIV_BOOKMARK_ENABLED = False
PIXIV_API_ENABLED = False
DB_ENABLE = False

# 下载自己的收藏和关注画师作品
USER_ID = "123456"
PIXIV_CRAWLER_ENABLED = True 
PIXIV_BOOKMARK_ENABLED = True
PIXIV_API_ENABLED = False
DB_ENABLE = False
```



2. 下载他人的pixiv收藏作品和关注画师作品

```python
# 将USER_ID替换为其他人或其他账号的UID即可
# 下载路径建议另选一个,免得和之前下载的重合在一起
ROOT_PATH = r"D:\follwing"
BOOKMARK_PATH = r"D:\bookmark"

USER_ID = "320757"
PIXIV_CRAWLER_ENABLED = True 
PIXIV_BOOKMARK_ENABLED = True
PIXIV_API_ENABLED = False
DB_ENABLE = False
```



3. 下载原图 + 采集数据 + API

```python
USER_ID = "123456"
# 控制开关
PIXIV_CRAWLER_ENABLED = True 
PIXIV_BOOKMARK_ENABLED = True
PIXIV_API_ENABLED = True

# 检测周期&最低限制按需更改就好,也可以采用默认配置
# API设置建议采用默认配置

DB_ENABLE = True
# 数据库连接信息以实际为准
DB_HOST = 'localhost'
DB_PORT = 3306
DB_USER = 'pixiv'
DB_PASSWD = 'Huawei12#$'
DB_DATABASE = 'moe'
DB_CHARSET = "utf8mb4"
```













​	