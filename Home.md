* 项目使用了数据库 PostgreSQL，缓存 Redis。
* 全部的内容都在 `articles` 这张表里，位于顶级的文章 `parent_id = 0`，主页的 `url` 须设置为 `home`（这是项目的约定）。 