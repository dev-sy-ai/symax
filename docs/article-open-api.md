# Symax VMS 文章开放 API v1

## 概览

文章 API 基于 `/api/v1/*` 路径，提供内容读取、创建、更新、发布、下线和图片上传能力。

读取和写入都必须通过文章 API Key 签名。接口只公开读取 `status=1` 的文章；草稿和下线内容不会出现在读取接口中。

### 基础地址

将 `https://article.example.com` 替换成文章站点绑定域名。例如：`https://article.example.com/api/v1/articles`

### API Key 从哪里来

进入 `?article&a=conf` 的“API 访问”标签页，点击“重新生成”并保存。API Key 是公开标识，Secret 只应保存在调用方服务端，用于计算签名；重新生成或更换配置名称后，旧凭据立即失效。

### 响应格式

```
{
  "data": {
    "article": { "id": 1001, "title": "示例文章", "status": 1 }
  }
}
```

失败时统一返回 `error.code` 和 `error.message`，同时使用相应 HTTP 状态码。

## 认证签名

每个请求必须带以下 HTTP Header：

| Header | 说明 |
| --- | --- |
| `X-Article-Key` | 在 `?article&a=conf` 中生成的 API Key。 |
| `X-Article-Timestamp` | Unix 秒级时间戳，服务器允许前后 300 秒。 |
| `X-Article-Nonce` | 每次请求唯一的随机字符串，重复 nonce 会被拒绝。 |
| `X-Article-Signature` | 使用 Secret 计算的 HMAC-SHA256 小写十六进制结果。 |
| `Content-Type` | JSON 写入使用 `application/json`；图片上传使用 `multipart/form-data`。 |

待签名字符串严格使用以下五段内容和换行符：

```
UPPERCASE_METHOD + "\n" +
PATH_WITH_RAW_QUERY + "\n" +
TIMESTAMP + "\n" +
NONCE + "\n" +
RAW_REQUEST_BODY
```

查询参数属于签名内容。GET 请求的 Body 为空字符串；multipart 上传的 `RAW_REQUEST_BODY` 是完整原始请求体，包含 boundary，不能改为 JSON 或文件 URL 后再签名。

### PHP 签名示例

```
$method = 'GET';
$path = '/api/v1/articles?content_type=1&limit=20';
$timestamp = (string) time();
$nonce = bin2hex(random_bytes(16));
$body = '';
$secret = '在文章配置页保存的 Secret';

$string = strtoupper($method) . "\n" . $path . "\n" . $timestamp . "\n" . $nonce . "\n" . $body;
$signature = hash_hmac('sha256', $string, $secret);

$headers = [
    'X-Article-Key: ' . $apiKey,
    'X-Article-Timestamp: ' . $timestamp,
    'X-Article-Nonce: ' . $nonce,
    'X-Article-Signature: ' . $signature,
];
```

## 权限范围

| Scope | 能力 |
| --- | --- |
| `articles.read` | 读取频道、栏目、已发布文章、详情和章节。 |
| `articles.write` | 创建或更新文章、正文、图集、软件信息和图片。 |
| `articles.publish` | 发布或下线文章。 |

API 配置页支持单独启用或停用每个 Scope。图片上传使用 `articles.write`。

## 接口目录

| 方法 | 路径 | Scope | 用途 |
| --- | --- | --- | --- |
| GET | `/api/v1/channels` | `articles.read` | 读取启用的频道列表。 |
| GET | `/api/v1/categories` | `articles.read` | 读取启用的栏目，可用 `channel_id` 过滤。 |
| GET | `/api/v1/articles` | `articles.read` | 文章分页列表，默认只返回 `pid=0` 的主条目。 |
| GET | `/api/v1/articles/{id}` | `articles.read` | 读取文章详情、MongoDB 正文、图集和 meta。 |
| GET | `/api/v1/articles/{id}/chapters` | `articles.read` | 读取漫画或分集的已发布章节。 |
| POST | `/api/v1/articles` | `articles.write` | 创建文章。未传 status 时默认已发布；草稿请显式传 `status: 0`。 |
| PUT / PATCH | `/api/v1/articles/{id}` | `articles.write` | 更新文章及正文，未提交字段保留原值。 |
| POST | `/api/v1/articles/{id}/publish` | `articles.publish` | 发布文章并刷新缓存。 |
| POST | `/api/v1/articles/{id}/unpublish` | `articles.publish` | 下线文章并从公开索引移除。 |
| POST | `/api/v1/media` | `articles.write` | 上传封面、正文图片、图集、漫画或软件截图。 |

列表支持 `page`、`limit`（最大 100）、`channel_id`、`cate_id`、`content_type`、`q`/`keyword` 和 `updated_since`。

## 字段映射

API 字段与后台“手动发布”页面的标题对应如下：

| API 字段 | 后台标题 | 说明 |
| --- | --- | --- |
| `title` | 文章标题 | 必填。 |
| `subtitle` | 副标题 | 可选。 |
| `content_type` | 内容类型 | `1` 文章、`2` 图集、`3` 漫画、`4` 下载、`5` 分集。 |
| `pid` | 所属主条目 | 漫画/分集章节必填，必须指向主条目且类型一致。 |
| `channel_id` | 所属频道 | 必须是启用的频道。 |
| `cate_id` | 所属栏目 | 必须属于所选频道且已启用。 |
| `status` | 状态 | `0` 草稿、`1` 已发布、`2` 已下线。 |
| `author` | 作者 | 可选。 |
| `source` | 来源 | 可选。 |
| `cover` | 封面图片 | 使用图片接口返回的 `url`。 |
| `keywords` | 关键词 | 后台逗号分隔文本。 |
| `description` | 文章摘要 | 可选。 |
| `content` | 文章内容 | HTML 正文；下载类型为软件介绍。 |
| `gallery` | 图片图集/漫画图片/软件截图 | 对象数组，使用上传接口返回的 `url`。 |
| `is_recommend` | 推荐到首页 | `0`/`1`。 |
| `is_top` | 置顶显示 | `0`/`1`。 |
| `software_version` | 软件版本号 | 下载类型，写入 `meta.software_version`。 |
| `file_size` | 文件大小 | 下载类型，写入 `meta.file_size`。 |
| `os_support` | 支持系统 | 下载类型数组：`windows`、`mac`、`linux`、`android`、`ios`。 |
| `download_links` | 下载链接 | 下载类型，结构为 `{type,name,url,code}`。 |

`gallery` 项结构为 `{url,title,sort}`，可选保留 `width`、`height`、`size`、`chapter`、`page`。

## 调用示例

### 创建普通文章

```
POST /api/v1/articles
{
  "title": "API 示例文章",
  "subtitle": "副标题",
  "content_type": 1,
  "channel_id": 3,
  "cate_id": 12,
  "author": "编辑部",
  "cover": "/webdata/article/images/12/api_cover.jpg",
  "keywords": "API,文章",
  "description": "文章摘要",
  "content": "<p>这里是正文 HTML。</p>",
  "status": 0,
  "is_recommend": 1,
  "is_top": 0
}
```

### 创建图集

```
POST /api/v1/articles
{
  "title": "图集示例",
  "content_type": 2,
  "channel_id": 3,
  "cate_id": 12,
  "gallery": [
    { "url": "/webdata/article/images/12/one.jpg", "title": "第一张", "sort": 1 },
    { "url": "/webdata/article/images/12/two.jpg", "title": "第二张", "sort": 2 }
  ]
}
```

### 创建下载内容

```
POST /api/v1/articles
{
  "title": "示例软件",
  "content_type": 4,
  "channel_id": 3,
  "cate_id": 12,
  "content": "<p>软件介绍</p>",
  "software_version": "3.2.1",
  "file_size": "128MB",
  "os_support": ["windows", "mac"],
  "download_links": [
    { "type": "official", "name": "官网下载", "url": "https://download.example.com/app.zip", "code": "" }
  ]
}
```

### 创建漫画章节

```
POST /api/v1/articles
{
  "pid": 1001,
  "title": "第 1 话",
  "content_type": 3,
  "channel_id": 3,
  "cate_id": 12,
  "gallery": [
    { "url": "/webdata/article/images/12/page-01.jpg", "page": 1 },
    { "url": "/webdata/article/images/12/page-02.jpg", "page": 2 }
  ]
}
```

### 发布和下线

```
POST /api/v1/articles/1001/publish
{}

POST /api/v1/articles/1001/unpublish
{}
```

## 图片上传

图片接口使用 `multipart/form-data`。单文件字段为 `file`，批量字段为 `files[]`；支持 JPG、PNG、GIF、WebP，单文件最大 5MB。

### 上传单张封面或正文图片

```
POST /api/v1/media
Content-Type: multipart/form-data

file: cover.jpg
```

### 批量上传图集

```
POST /api/v1/media
Content-Type: multipart/form-data

files[]: page-01.jpg
files[]: page-02.jpg
```

成功响应中的 `data.images` 包含 `url`、`width`、`height`、`size` 和 `sort`。将返回的 `url` 写入 `cover`、正文 HTML 或 `gallery`。

上传请求的签名 Body 必须是完整原始 multipart 请求体，包含 boundary 和文件内容。代理或客户端不能重新组装 Body 后复用原签名。

## 错误处理

| HTTP 状态 | 常见原因 | 处理方式 |
| --- | --- | --- |
| 401 | 缺少 Header、签名不一致、时间戳超时或 nonce 重复。 | 确认原始 Body、路径与 query、时间戳和 nonce 均未被代理改写。 |
| 403 | Key 已停用或 Scope 不足。 | 在 `?article&a=conf` 检查 Key 状态和权限范围。 |
| 404 | 资源不存在，或操作路径不支持。 | 确认文章 ID、章节路径和资源状态。 |
| 422 | 字段缺失、栏目不匹配、内容类型不合法或图片上传失败。 | 根据 `error.message` 修正请求字段。 |
| 503 | nonce Redis、MySQL 或 MongoDB 不可用。 | 稍后重试，并检查文章站点基础服务状态。 |

```
{
  "error": {
    "code": 422,
    "message": "valid cate_id is required"
  }
}
```
