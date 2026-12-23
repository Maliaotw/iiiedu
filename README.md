# iiiedu

資策會課程資料的分析與查詢網站：把課程 Excel 匯入 PostgreSQL，用 Highcharts 看熱門課程、認證與主題分布，也能依類型、主題、領域查課程。

- **趨勢圖表**：十大課程、十大認證、十大語言、各主題（大數據／AI、數位行銷、智慧產業等）的課程分布。
- **課程查詢**：專業課程、認證課程、養成班分頁列出，可搜尋課程名稱。
- **主題與領域**：依主題、領域（Series）瀏覽相關課程與校區。
- **資料匯入**：`ingest_data` 指令讀 `data/raw/iiiedu.xlsx`，清洗後寫進資料庫。
- **容器化部署**：Docker 映像內含 uWSGI，靜態檔由 uWSGI 直接提供，適合放在 NAS 或小型伺服器。

技術：Python 3.12、Django、Pandas、Django REST Framework、PostgreSQL、Semantic UI + Highcharts + jQuery、uv、uWSGI、Docker。

| 課程月份分布（分析圖範例） |
| --- |
| ![課程前 10 名的月份分布](static/images/TopCourse_M.png) |

上圖是用 Pandas 分析課程資料產出的圖，網站本身的畫面還沒有截圖。

---

## 快速開始

需要 [uv](https://docs.astral.sh/uv/) 與 PostgreSQL。

```bash
uv sync                          # 安裝依賴並建立虛擬環境
cp .env.example .env             # 填入 DJANGO_SECRET_KEY 與 DATABASE_URL
uv run manage.py migrate

# 把課程資料放到 data/raw/iiiedu.xlsx 後匯入（這個檔案不在 repo 裡）
uv run manage.py ingest_data

uv run manage.py runserver       # 打開 http://127.0.0.1:8000/
```

圖表頁不需要先匯入資料，讀的是 repo 裡的 `static/data/iiiedu/chart_data.json`；課程列表與搜尋要先匯入。

### Docker 部署

```bash
docker build -t iiiedu:latest .
docker run -d -p 8001:8001 --env-file .env iiiedu:latest
```

容器啟動時會先 `collectstatic`，再用 uWSGI 在 8001 埠啟動，`/static` 由 uWSGI 的 `static-map` 直接提供。要推到 NAS 的私有映像倉庫時，在 tag 前面加上 `<NAS_IP>:<PORT>/`，版本號跟著 `pyproject.toml`。

---

## 專案結構

```
apps/iiiedu/
  management/commands/ingest_data.py   Excel 匯入資料庫
  models.py                            課程、標籤、校區、領域等資料表
  views.py                             圖表、課程列表、搜尋
config/                                Django 設定（settings、urls、wsgi）
templates/                             頁面模板
static/                                前端資源（Semantic UI、Highcharts）與 data/iiiedu/chart_data.json
Dockerfile、uwsgi.ini                  容器與 uWSGI 設定
```

## 設定

環境變數寫在 `.env`（範本是 `.env.example`，`.env` 不進 git）：

- `DJANGO_SECRET_KEY`
- `DEBUG`：正式環境請設 `False`
- `ALLOWED_HOSTS`：用逗號分隔
- `DATABASE_URL`：例如 `postgres://user:password@host:5432/iiiedu`

Django Admin 沒有開啟。

## 已知限制

- 圖表資料是事先算好的 `chart_data.json`，`ingest_data` 只更新資料庫、不會重算圖表。
- 原始課程 Excel 不在 repo 裡，要自己準備欄位相同的檔案才能匯入。
