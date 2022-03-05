### `/api/v2/get-info` 获取指定pid的数据

**请求类型**: POST

**参数**

| 字段名 | 数据类型 |   默认   | 必需 |             说明             |
| :----: | :------: | :------: | ---- | :--------------------------: |
|  pid   |   int    |    -     | 是   |      需要查询的插画pid       |
| table  |   str    | bookmark | 否   | 指定数据表（建议开发者使用） |

**响应数据**

| 字段名  |   数据类型    |       说明        |
| :-----: | :-----------: | :---------------: |
| result  | [{...}] or [] | 对应pid插画的数据 |
|  error  |     bool      |   是否出现错误    |
| message |      str      |     错误信息      |

**请求参数示例**

| 字段名 |    值    |
| :----: | :------: |
|  pid   | 55775420 |
| table  | bookmark |

**响应示例**(2022.3)

```json
{
    "error": false,
    "message": "",
    "result": [
        {
            "bookmarkCount": 79,
            "commentCount": 0,
            "id": 17195,
            "illustType": 0,
            "illust_level": "R",
            "is_r18": 0,
            "likeCount": 73,
            "original": "https://i.pximg.net/img-original/img/2016/03/12/21/52/10/55775420_p0.jpg",
            "pageCount": 1,
            "pid": 55775420,
            "purl": "https://www.pixiv.net/artworks/55775420",
            "reverse_url": "https://pixiv.cat/55775420.jpg",
            "reverse_url_api_original": "https://i.pixiv.re/img-original/img/2016/03/12/21/52/10/55775420_p0.jpg",
            "reverse_url_api_regular": "https://i.pixiv.re/img-master/img/2016/03/12/21/52/10/55775420_p0_master1200.jpg",
            "score": 0.057,
            "tag": "藤牧 もちこ、初音ミク/初音未来、よし、結婚しよう/Sure, let's get married",
            "title": "39(*‘ω‘ *)！",
            "uid": 15980223,
            "urls": "{'mini': 'https://i.pximg.net/c/48x48/img-master/img/2016/03/12/21/52/10/55775420_p0_square1200.jpg', 'thumb': 'https://i.pximg.net/c/250x250_80_a2/img-master/img/2016/03/12/21/52/10/55775420_p0_square1200.jpg', 'small': 'https://i.pximg.net/c/540x540_70/img-master/img/2016/03/12/21/52/10/55775420_p0_master1200.jpg', 'regular': 'https://i.pximg.net/img-master/img/2016/03/12/21/52/10/55775420_p0_master1200.jpg', 'original': 'https://i.pximg.net/img-original/img/2016/03/12/21/52/10/55775420_p0.jpg'}",
            "userName": "藤牧 もちこ",
            "viewCount": 1381
        }
    ]
}
```

**json字段说明**

| 字段                     | 说明                                                  |
| ------------------------ | ----------------------------------------------------- |
| bookmarkCount            | 收藏数                                                |
| commentCount             | 评论数                                                |
| id                       | -                                                     |
| illustType               | -                                                     |
| illust_level             | PixiC自定插画稀有度                                   |
| is_r18                   | 0为非R18，1为R18                                      |
| likeCount                | 喜欢数                                                |
| original                 | 反代原图链接                                          |
| pageCount                | 页数                                                  |
| pid                      | 作品pid                                               |
| purl                     | 作品页面                                              |
| reverse_url              | 反代链接                                              |
| reverse_url_api_original | 反代原图链接 (通过反代API) ,主要供阅读订阅源使用      |
| reverse_url_api_regular  | 反代大图链接 (通过反代API) ,主要供阅读订阅源使用      |
| score                    | PixiC自定插画得分                                     |
| tag                      | 标签组,各个标签以'、'分隔,原标签与翻译标签以 '/' 分隔 |
| title                    | 插画标题                                              |
| uid                      | 作者uid                                               |
| urls                     | 链接组                                                |
| userName                 | 作者昵称                                              |
| viewCount                | 浏览数                                                |



### `/api/v2/random` 随机返回插画

**请求类型**: POST

**参数**

|    字段名    | 数据类型 |  默认值  | 必需 |                       说明                        |
| :----------: | :------: | :------: | ---- | :-----------------------------------------------: |
|     num      |   int    |    1     | 否   |     返回的作品数量, 1~10范围内, 超出则返回1条     |
|    extra     |   str    |   None   | 否   |      tag，如：原创,女孩子或碧蓝航线，最多2个      |
|    limit     |   int    |   None   | 否   |     作品最低收藏数限制，如：1000 (**纯数字**)     |
| illust_level |   str    |   None   | 否   | 作品的稀有度范围(R,SR,SSR,UR)<br />如：SSR,UR或SR |
|    is_r18    |   str    |   True   | 否   | 用于设置是否返回R18图片<br />True - 开，False- 关 |
|    table     |   str    | bookmark | 否   |          指定查询的表（建议开发者使用）           |



**响应数据**

| 字段名  |         数据类型          |        说明        |
| :-----: | :-----------------------: | :----------------: |
| result  | [{...},{...}, ....] or [] | 对应pid插画的数据  |
|  error  |           bool            |    是否出现错误    |
| message |            str            |      错误信息      |
|  count  |            int            | 符合条件的插画数量 |

**请求参数示例**

|    字段名    |             值             |
| :----------: | :------------------------: |
|     num      |             3              |
|    extra     | 原创,女孩子 或 单tag：原创 |
|    limit     |            3000            |
| illust_level |     SSR,UR 或 单一：UR     |
|    is_r18    |       False or True        |
|    table     |          bookmark          |

**响应示例** (2022.3)

```json
{
    "count": 600,
    "error": false,
    "message": "",
    "result": [
        {
            "bookmarkCount": 10529,
            "commentCount": 14,
            "id": 30048,
            "illustType": 0,
            "illust_level": "SSR",
            "is_r18": 0,
            "likeCount": 6345,
            "original": "https://i.pximg.net/img-original/img/2021/12/12/00/00/08/94717578_p0.jpg",
            "pageCount": 1,
            "pid": 94717578,
            "purl": "https://www.pixiv.net/artworks/94717578",
            "reverse_url": "https://pixiv.cat/94717578.jpg",
            "reverse_url_api_original": "https://i.pixiv.re/img-original/img/2021/12/12/00/00/08/94717578_p0.jpg",
            "reverse_url_api_regular": "https://i.pixiv.re/img-master/img/2021/12/12/00/00/08/94717578_p0_master1200.jpg",
            "score": 0.262,
            "tag": "三つ葉ちょこ、オリジナル/原创、女の子/女孩子、銀髪/银发、仕事絵/商业绘图、白髪/白发、ツインテール/双马尾、ニーソ/过膝袜、巨乳/large breasts、セーラー水着/水手服泳装",
            "title": "「やっと会えたね…♡」",
            "uid": 8532469,
            "urls": "{'mini': 'https://i.pximg.net/c/48x48/custom-thumb/img/2021/12/12/00/00/08/94717578_p0_custom1200.jpg', 'thumb': 'https://i.pximg.net/c/250x250_80_a2/custom-thumb/img/2021/12/12/00/00/08/94717578_p0_custom1200.jpg', 'small': 'https://i.pximg.net/c/540x540_70/img-master/img/2021/12/12/00/00/08/94717578_p0_master1200.jpg', 'regular': 'https://i.pximg.net/img-master/img/2021/12/12/00/00/08/94717578_p0_master1200.jpg', 'original': 'https://i.pximg.net/img-original/img/2021/12/12/00/00/08/94717578_p0.jpg'}",
            "userName": "三つ葉ちょこ",
            "viewCount": 40213
        },
        {
            "bookmarkCount": 9396,
            "commentCount": 4,
            "id": 12136,
            "illustType": 0,
            "illust_level": "SSR",
            "is_r18": 0,
            "likeCount": 6027,
            "original": "https://i.pximg.net/img-original/img/2020/09/30/21/44/03/84713505_p0.png",
            "pageCount": 1,
            "pid": 84713505,
            "purl": "https://www.pixiv.net/artworks/84713505",
            "reverse_url": "https://pixiv.cat/84713505.png",
            "reverse_url_api_original": "https://i.pixiv.re/img-original/img/2020/09/30/21/44/03/84713505_p0.png",
            "reverse_url_api_regular": "https://i.pixiv.re/img-master/img/2020/09/30/21/44/03/84713505_p0_master1200.jpg",
            "score": 0.296,
            "tag": "ねこ鳴都、オリジナル/原创、女の子/女孩子、お尻/臀部、ほくろ/痣、猫耳/cat ears",
            "title": "猫メイド",
            "uid": 13669376,
            "urls": "{'mini': 'https://i.pximg.net/c/48x48/img-master/img/2020/09/30/21/44/03/84713505_p0_square1200.jpg', 'thumb': 'https://i.pximg.net/c/250x250_80_a2/img-master/img/2020/09/30/21/44/03/84713505_p0_square1200.jpg', 'small': 'https://i.pximg.net/c/540x540_70/img-master/img/2020/09/30/21/44/03/84713505_p0_master1200.jpg', 'regular': 'https://i.pximg.net/img-master/img/2020/09/30/21/44/03/84713505_p0_master1200.jpg', 'original': 'https://i.pximg.net/img-original/img/2020/09/30/21/44/03/84713505_p0.png'}",
            "userName": "ねこ鳴都(meito)",
            "viewCount": 31793
        },
        {
            "bookmarkCount": 9160,
            "commentCount": 24,
            "id": 28098,
            "illustType": 0,
            "illust_level": "SSR",
            "is_r18": 0,
            "likeCount": 5511,
            "original": "https://i.pximg.net/img-original/img/2021/12/11/00/00/01/94694356_p0.jpg",
            "pageCount": 1,
            "pid": 94694356,
            "purl": "https://www.pixiv.net/artworks/94694356",
            "reverse_url": "https://pixiv.cat/94694356.jpg",
            "reverse_url_api_original": "https://i.pixiv.re/img-original/img/2021/12/11/00/00/01/94694356_p0.jpg",
            "reverse_url_api_regular": "https://i.pixiv.re/img-master/img/2021/12/11/00/00/01/94694356_p0_master1200.jpg",
            "score": 0.296,
            "tag": "三つ葉ちょこ、オリジナル/原创、女の子/女孩子、仕事絵/商业绘图、白髪/白发、銀髪/银发、黒髪/黑发、ツインテール/双马尾、着物/和服、乳合わせ/乳房相接触、オリジナル7500users入り/原创7500收藏",
            "title": "「どっちにする…？」",
            "uid": 8532469,
            "urls": "{'mini': 'https://i.pximg.net/c/48x48/img-master/img/2021/12/11/00/00/01/94694356_p0_square1200.jpg', 'thumb': 'https://i.pximg.net/c/250x250_80_a2/img-master/img/2021/12/11/00/00/01/94694356_p0_square1200.jpg', 'small': 'https://i.pximg.net/c/540x540_70/img-master/img/2021/12/11/00/00/01/94694356_p0_master1200.jpg', 'regular': 'https://i.pximg.net/img-master/img/2021/12/11/00/00/01/94694356_p0_master1200.jpg', 'original': 'https://i.pximg.net/img-original/img/2021/12/11/00/00/01/94694356_p0.jpg'}",
            "userName": "三つ葉ちょこ",
            "viewCount": 30998
        }
    ]
}
```



