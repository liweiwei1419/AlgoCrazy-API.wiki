* 项目使用了数据库 PostgreSQL，缓存 Redis。
* 全部的内容都在 `articles` 这张表里，位于顶级的文章 `parent_id = 0`，主页的 `url` 须设置为 `home`（这是项目的约定）。 

## 录入文章的步骤

需要使用到的 SQL

```
-- 设置章节显示顺序

select a.id, a.title, a.display_order
from articles a
order by id
```
