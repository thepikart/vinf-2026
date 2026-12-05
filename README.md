# VINF

## Project structure
```bash
custom_crawler/
  ├── crawler.py
  ├── extractor.py
  ├── indexer.py
  ├── search.py
data/ (not committed)
  ├── lucene_index/
  ├── pages/
  ├── spark/
      ├── podcasts_wiki.jsonl
      ├── podcasts.jsonl
      ├── wiki.jsonl
  ├── wiki/
  ├── discovered.tsv
  ├── index.jsonl
  ├── indexed_docs.tsv
  ├── pages.tsv
  ├── podcasts.jsonl
  ├── processed.tsv
  ├── sitemaps.tsv
docker/
  ├── docker-compose.yml
  ├── Dockerfile
pylucene/
  ├── lucene_compare.py
  ├── lucene_indexer.py
  ├── lucene_search.py
spark/
  ├── pages_extract.py
  ├── pages_join.py
  ├── wiki_extract.py
  ├── wiki_parser.py
.gitignore
README.md
requirements.txt
utils.py
```

## Running the project
```bash
python -m venv .venv
pip install -r requirements.txt
```

### custom_crawler commands
```bash
python -m custom_crawler.crawler
python -m custom_crawler.extractor
python -m custom_crawler.indexer
python -m custom_crawler.search
```

### spark commands
```bash
docker compose -f docker/docker-compose.yml run spark python -m spark.pages_extract
docker compose -f docker/docker-compose.yml run spark python -m spark.wiki_extract
docker compose -f docker/docker-compose.yml run spark python -m spark.pages_join
```

### pylucene commands
```bash
docker compose -f docker/docker-compose.yml up -d pylucene
docker compose -f docker/docker-compose.yml exec pylucene python -m pylucene.lucene_indexer
docker compose -f docker/docker-compose.yml exec pylucene python -m pylucene.lucene_search
```