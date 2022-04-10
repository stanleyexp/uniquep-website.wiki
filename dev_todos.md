## todos

- 網站 (django)
  - api 查詢uniqueness  point
  - api 建立uniqueness  point (上傳 `uniqueness point.csv`)
  - auth by GitHub organization to call api(建立uniqueness  point)
  - [asyncpg](https://github.com/MagicStack/asyncpg) ~~psycopg2~~ (postgres driver), prevent sql injection
- 儲存trie結構 (postgres ltree)
  - test locally
  - [CockroachDB Free Tier](https://www.cockroachlabs.com) (it has NOT supported `ltree` yet 😞 )
- db
  - schema
    - Table [uniqueness point] (columns as same as `uniqueness-point-ipa.csv`)
      - "正體字", "拼音", "uniqueness point index", "uniqueness point alphabet"
    - Table [trie]
    - Table 加入其他語言的詞庫 (generalized) -> `辭庫名稱`, `語言(en, fr, zh)`
  - [connection pool, pgBouncer](https://gist.github.com/dbist/6684cf222f685af67d1edabd701e0b3d)
  - materialized view
  - partitioning

- 部署到 Vercel
- 流程
  - 新增 uniqueness  point
    - uniquep產生`ipa.csv` -> 上傳到網站(後端處理資料並儲存到資料庫)
  - 查詢 uniqueness  point
    - 網站查詢 (後端到資料庫撈資料 using Postgres Full-text search + 分頁)

- Monitoring
  - [Checkly](https://vercel.com/integrations/checkly)

- cdn [vercel cache](https://vercel.com/docs/concepts/edge-network/caching)

--- 

## enhancement
 - [django 多語系](https://github.com/twtrubiks/django-translation-tutorial)
 - [optimizing-postgres-trigram-search](https://alexklibisz.com/2022/02/18/optimizing-postgres-trigram-search.html)
 - Dockerization
   - [docker-tutorial](https://github.com/twtrubiks/docker-tutorial)
   - [How to initialize a Django project with Poetry and Docker.](https://medium.com/@samwelkanda/how-to-initialize-a-django-project-with-poetry-and-docker-ef4997006f2f)
  