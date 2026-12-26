<p align="center">
  <img src="assets/banner.svg" alt="Awesome Full-Text Search Engine Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Full-Text-Search-Engine/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Full-Text-Search-Engine?style=flat-square&color=gold" alt="GitHub Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Full-Text-Search-Engine/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Full-Text Search Engine

### 🚀 Top Full-Text Search Engines, Hybrid BM25 + Vector Databases & Enterprise AI Discovery Ecosystem

**Curated List of SaaS/Commercial Search Platforms & Open-Source GitHub Projects**  
*Focused on Distributed Inverted-Index & BM25 Search Engines, Typo-Tolerant Instant Search-as-You-Type, Hybrid Lexical + Dense Vector Search, Embedded & Database-Native Search Extensions, Log/Object-Storage Search & Enterprise AI RAG Discovery*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial search platforms** and **open-source projects** for **Full-Text Search Engines**. These search databases, inverted-index libraries, hybrid BM25 + vector engines, and database-native extensions power sub-50ms e-commerce product discovery, typo-tolerant autocomplete, faceted filtering, log analytics, and permission-aware enterprise RAG retrieval across billions of documents.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global enterprise and full-text search software market is estimated at **$5.5B–$7B+ annually**, accelerating rapidly as organizations adopt hybrid lexical (BM25) + dense vector search for AI/RAG applications. The sector is **moderately fragmented**: hyperscalers and incumbents (AWS, Elastic, MongoDB) command the largest revenue share, while specialized challengers (Algolia, Coveo, Meilisearch, Typesense, Vespa) compete fiercely on sub-50ms latency, developer experience, and AI-native relevance.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon OpenSearch Service](https://amazon.com)** | Fully managed AWS deployment of open-source OpenSearch supporting serverless collections, neural hybrid search pipelines, ultra-warm S3 tiers, and fine-grained security. | ~$0.036/hr (~$26/mo) for `t3.small.search` | 12-month AWS Free Tier: 750 hrs/mo of `t2.small.search` or `t3.small.search` + 10 GB/mo EBS storage | ~$100B+ AWS annual revenue (Amazon) |
| **[MongoDB Atlas Search](https://mongodb.com)** | Fully managed Apache Lucene-powered full-text and hybrid vector search engine embedded directly inside MongoDB Atlas with automatic index sync, fuzzy matching, facets, and autocomplete. | $0.011/hr (~$8/mo) Flex tier; $0.08/hr (~$58/mo) dedicated M10 | Free forever (M0): 512 MB storage, shared vCPU/RAM (~100 ops/sec), max 500 connections | ~$2.5B–$2.9B annual revenue (~$22B–$23B market cap) |
| **[Elastic Cloud (Elasticsearch & Elastic Enterprise Search)](https://elastic.co)** | Cloud-hosted distributed search and analytics engine combining BM25 lexical scoring, ELSER sparse vectors, dense k-NN search, and real-time log/document indexing. | $99/mo (Standard hosted base configuration) | 14-day free trial across Search, Observability, and Security | ~$1.87B annual revenue (~$9.5B market cap) |
| **[Swiftype (Elastic Site Search)](https://swiftype.com)** | Hosted site and app search platform featuring automated web crawlers, customizable relevance weighting, synonym management, and real-time search analytics. | $79/mo (Standard Site Search tier) | 14-day free trial (no credit card required) | ~$1.87B annual revenue (~$9.5B market cap, Elastic N.V.) |
| **[Algolia](https://algolia.com)** | Ultra-fast hosted NeuralSearch API uniting typo-tolerant keyword matching, semantic vector retrieval, AI re-ranking, and dynamic merchandising for e-commerce and SaaS apps. | $0.50 per 1K extra searches & $0.40 per 1K extra records (Grow) | Free forever (Build): 10,000 search requests/mo, 50,000 records, 1 GB index, 5,000 recommendations/mo | ~$1.1B valuation (Series C) |
| **[Coveo](https://coveo.com)** | Enterprise AI relevance and federated search platform delivering personalized, permission-trimmed search and generative answering across commerce, service, and workplace repositories. | ~$600/mo base package (~$990/mo for Salesforce Pro+) | 14- to 30-day free trial / sandbox environment | ~$148M–$158M annual revenue (~$270M–$300M+ EV) |
| **[Lucidworks](https://lucidworks.com)** | Enterprise search and AI discovery platform built on Apache Solr offering hybrid semantic-lexical search, signal-based behavioral ranking, and large-scale catalog merchandising. | ~$28,000/yr minimum enterprise contract (custom quote) | Sales-led custom PoC / demo only (no self-serve free trial) | ~$45M–$75M est. revenue (~$270M–$370M Series F valuation) |
| **[Vespa Cloud](https://vespa.ai)** | Managed big-data serving engine running hybrid lexical BM25, multi-vector ColBERT/dense retrieval, and machine-learned tensor ranking models across billions of documents. | Resource-based hourly billing (vCPU, RAM, disk, GPU) | $300 in free trial credits (no credit card required; auto-pauses when exhausted) | ~$6M–$11M est. ARR (~$124M Series A valuation) |
| **[Meilisearch Cloud](https://meilisearch.com)** | Fully managed cloud service for the open-source Rust Meilisearch engine featuring instant search-as-you-type, hybrid semantic search, multi-tenant API keys, and zero-ops scaling. | ~$15–$20/mo (Cloud XS instance) | 14-day free trial (no credit card required) | ~$1M–$10M est. revenue (~$60M Series A valuation) |
| **[Typesense Cloud](https://typesense.org)** | Managed cloud hosting for the open-source C++ Typesense search engine offering globally distributed Search Delivery Networks (SDNs), sub-50ms typo tolerance, and built-in vector embeddings. | ~$16–$22/mo (~$0.02–$0.03/hr for 0.5 GB RAM / Burst vCPU) | One-time free tier: 720 cluster-hours + 10 GB outbound bandwidth | Venture-backed startup (seed/venture-funded; private) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub star count (descending):

- **[Elasticsearch (`elastic/elasticsearch`)](https://github.com/elastic/elasticsearch)** <a href="https://github.com/elastic/elasticsearch/stargazers"><img src="https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white" alt="GitHub stars"/></a>  
  Industry-standard distributed RESTful search and analytics engine built on Apache Lucene, supporting BM25 full-text search, dense vector k-NN, ELSER sparse vectors, and petabyte-scale log analytics.

- **[Meilisearch (`meilisearch/meilisearch`)](https://github.com/meilisearch/meilisearch)** <a href="https://github.com/meilisearch/meilisearch/stargazers"><img src="https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white" alt="GitHub stars"/></a>  
  Flagship developer-first open-source search engine written in Rust (Algolia alternative) delivering out-of-the-box sub-50ms typo tolerance, prefix search, faceted filtering, geo-search, and hybrid semantic search.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** <a href="https://github.com/duckdb/duckdb/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white" alt="GitHub stars"/></a>  
  In-process analytical SQL database featuring a built-in FTS extension for BM25 full-text indexing and querying directly over Parquet, CSV, and local tables.

- **[Onyx (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** <a href="https://github.com/onyx-dot-app/onyx/stargazers"><img src="https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white" alt="GitHub stars"/></a>  
  Premier open-source Enterprise AI Search and RAG platform (Coveo/Glean alternative) indexing 40+ workplace sources (Google Drive, Slack, SharePoint, Jira, Confluence) with hybrid BM25 + vector retrieval and ACL permission trimming.

- **[Typesense (`typesense/typesense`)](https://github.com/typesense/typesense)** <a href="https://github.com/typesense/typesense/stargazers"><img src="https://img.shields.io/github/stars/typesense/typesense?style=social&color=white" alt="GitHub stars"/></a>  
  Ultra-fast, in-memory open-source search engine written in C++ featuring instant typo-tolerant lookup, conversational RAG search, dynamic range faceting, JOINs, and Raft high-availability clustering.

- **[PostgreSQL (`postgres/postgres`)](https://github.com/postgres/postgres)** <a href="https://github.com/postgres/postgres/stargazers"><img src="https://img.shields.io/github/stars/postgres/postgres?style=social&color=white" alt="GitHub stars"/></a>  
  Native relational full-text and trigram fuzzy-matching engine (`tsvector` + `GIN` + `pg_trgm`) built directly into PostgreSQL—providing transactional consistency, multi-language stemming, and `ts_rank` relevance scoring.

- **[Sonic (`valeriansaliou/sonic`)](https://github.com/valeriansaliou/sonic)** <a href="https://github.com/valeriansaliou/sonic/stargazers"><img src="https://img.shields.io/github/stars/valeriansaliou/sonic?style=social&color=white" alt="GitHub stars"/></a>  
  Fast, lightweight, schema-less search backend written in Rust designed to normalize and index identifiers in microseconds with minimal RAM usage.

- **[ZincSearch (`zincsearch/zincsearch`)](https://github.com/zincsearch/zincsearch)** <a href="https://github.com/zincsearch/zincsearch/stargazers"><img src="https://img.shields.io/github/stars/zincsearch/zincsearch?style=social&color=white" alt="GitHub stars"/></a>  
  Lightweight, single-binary open-source search engine in Go offering Elasticsearch-compatible ingestion APIs with a tiny memory footprint for resource-constrained deployments.

- **[Tantivy (`quickwit-oss/tantivy`)](https://github.com/quickwit-oss/tantivy)** <a href="https://github.com/quickwit-oss/tantivy/stargazers"><img src="https://img.shields.io/github/stars/quickwit-oss/tantivy?style=social&color=white" alt="GitHub stars"/></a>  
  Blazing-fast open-source full-text search engine library written in Rust (inspired by Apache Lucene) featuring SIMD-accelerated indexing, BM25 scoring, and multi-language bindings (`tantivy-py`).

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** <a href="https://github.com/opensearch-project/OpenSearch/stargazers"><img src="https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white" alt="GitHub stars"/></a>  
  Apache 2.0-licensed distributed search and analytics engine forked from Elasticsearch 7.10 supporting petabyte-scale inverted indexes, k-NN vector search, hybrid neural pipelines, and OpenSearch Dashboards.

- **[FlexSearch (`nextapps-de/flexsearch`)](https://github.com/nextapps-de/flexsearch)** <a href="https://github.com/nextapps-de/flexsearch/stargazers"><img src="https://img.shields.io/github/stars/nextapps-de/flexsearch?style=social&color=white" alt="GitHub stars"/></a>  
  Ultra-fast, zero-dependency open-source JavaScript full-text search library for browser and Node.js applications supporting contextual scoring, prefix matching, and fuzzy tolerances.

- **[Manticore Search (`manticoresoftware/manticoresearch`)](https://github.com/manticoresoftware/manticoresearch)** <a href="https://github.com/manticoresoftware/manticoresearch/stargazers"><img src="https://img.shields.io/github/stars/manticoresoftware/manticoresearch?style=social&color=white" alt="GitHub stars"/></a>  
  High-performance open-source C++ search database (modern Sphinx Search successor) featuring native SQL protocol compatibility, columnar storage, real-time indexes, and vector search with minimal RAM footprint.

- **[Quickwit (`quickwit-oss/quickwit`)](https://github.com/quickwit-oss/quickwit)** <a href="https://github.com/quickwit-oss/quickwit/stargazers"><img src="https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white" alt="GitHub stars"/></a>  
  Cloud-native, distributed open-source search engine built on Tantivy in Rust that indexes and searches terabytes of immutable JSON/log/document archives directly on S3/MinIO object storage.

- **[SQLite FTS5 (`sqlite/sqlite`)](https://github.com/sqlite/sqlite)** <a href="https://github.com/sqlite/sqlite/stargazers"><img src="https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white" alt="GitHub stars"/></a>  
  Zero-dependency, embedded open-source BM25 full-text search virtual table module built into SQLite for fast offline mobile, desktop, and edge search.

- **[Bleve (`blevesearch/bleve`)](https://github.com/blevesearch/bleve)** <a href="https://github.com/blevesearch/bleve/stargazers"><img src="https://img.shields.io/github/stars/blevesearch/bleve?style=social&color=white" alt="GitHub stars"/></a>  
  Modern text indexing and full-text search library for Go supporting faceting, highlighting, geospatial queries, and custom analyzers.

- **[Orama (`oramasearch/orama`)](https://github.com/oramasearch/orama)** <a href="https://github.com/oramasearch/orama/stargazers"><img src="https://img.shields.io/github/stars/oramasearch/orama?style=social&color=white" alt="GitHub stars"/></a>  
  Complete, zero-dependency TypeScript full-text, vector, and hybrid search engine designed to run in browsers, edge workers, and Node.js.

- **[ParadeDB (`paradedb/paradedb` - `pg_search`)](https://github.com/paradedb/paradedb)** <a href="https://github.com/paradedb/paradedb/stargazers"><img src="https://img.shields.io/github/stars/paradedb/paradedb?style=social&color=white" alt="GitHub stars"/></a>  
  Modern open-source PostgreSQL extension embedding Tantivy BM25 full-text search, custom tokenizers, and faceted aggregations directly inside PostgreSQL tables with zero external ETL sync lag.

- **[Vespa (`vespa-engine/vespa`)](https://github.com/vespa-engine/vespa)** <a href="https://github.com/vespa-engine/vespa/stargazers"><img src="https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white" alt="GitHub stars"/></a>  
  Industrial-strength open-source search and tensor-ranking engine uniting BM25 full-text search, multi-vector ColBERT/dense embeddings, streaming mode, and real-time structured filtering at massive scale.

- **[MiniSearch (`lucaong/minisearch`)](https://github.com/lucaong/minisearch)** <a href="https://github.com/lucaong/minisearch/stargazers"><img src="https://img.shields.io/github/stars/lucaong/minisearch?style=social&color=white" alt="GitHub stars"/></a>  
  Tiny, powerful in-memory full-text search engine for JavaScript with prefix search, fuzzy matching, field boosting, and auto-suggest.

- **[Pagefind (`CloudCannon/pagefind`)](https://github.com/CloudCannon/pagefind)** <a href="https://github.com/CloudCannon/pagefind/stargazers"><img src="https://img.shields.io/github/stars/CloudCannon/pagefind?style=social&color=white" alt="GitHub stars"/></a>  
  Innovative open-source static search library written in Rust generating chunked WebAssembly search indexes at build time—delivering instant search across massive documentation sites with zero backend server.

- **[Apache Lucene (`apache/lucene`)](https://github.com/apache/lucene)** <a href="https://github.com/apache/lucene/stargazers"><img src="https://img.shields.io/github/stars/apache/lucene?style=social&color=white" alt="GitHub stars"/></a>  
  Foundational, high-performance open-source Java search engine library powering Elasticsearch, OpenSearch, Apache Solr, and MongoDB Atlas Search with Block-Max WAND BM25 and HNSW vector indexes.

- **[OpenSearch Dashboards (`opensearch-project/OpenSearch-Dashboards`)](https://github.com/opensearch-project/OpenSearch-Dashboards)** <a href="https://github.com/opensearch-project/OpenSearch-Dashboards/stargazers"><img src="https://img.shields.io/github/stars/opensearch-project/OpenSearch-Dashboards?style=social&color=white" alt="GitHub stars"/></a>  
  Open-source visualization and search workbench for exploring OpenSearch indices, tuning relevance pipelines, and monitoring cluster shard health.

- **[Apache Solr (`apache/solr`)](https://github.com/apache/solr)** <a href="https://github.com/apache/solr/stargazers"><img src="https://img.shields.io/github/stars/apache/solr?style=social&color=white" alt="GitHub stars"/></a>  
  Mature, battle-tested open-source enterprise search platform built on Apache Lucene providing distributed SolrCloud indexing, rich faceting, hit highlighting, spatial search, and dense vector retrieval.

- **[Xapian (`xapian/xapian`)](https://github.com/xapian/xapian)** <a href="https://github.com/xapian/xapian/stargazers"><img src="https://img.shields.io/github/stars/xapian/xapian?style=social&color=white" alt="GitHub stars"/></a>  
  Veteran, rock-solid open-source probabilistic information retrieval library written in C++ with bindings across Python, PHP, Ruby, Perl, and Java.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉 Open a PR to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Full-Text-Search-Engine&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Full-Text-Search-Engine&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Full-Text-Search-Engine&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Full-Text-Search-Engine&type=Date" />
 </picture>
</a>

---

## ⚠️ Disclaimer

This list is for informational and educational purposes only. Pricing, free tier limits, and company valuations/revenues change frequently—always verify directly with the respective vendor or repository.
