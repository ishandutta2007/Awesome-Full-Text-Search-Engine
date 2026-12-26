# Awesome-Full-Text-Search-Engine

## Top Full-Text Search Engine Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Distributed Inverted-Index & BM25 Search Engines, Typo-Tolerant Instant Search-as-You-Type, Hybrid Lexical + Dense Vector Search, Embedded & Database-Native Search Extensions, Log/Object-Storage Search & Enterprise AI Discovery*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Full-Text Search Engines**. These search databases, inverted-index libraries, hybrid BM25 + vector engines, and database-native extensions power sub-50ms e-commerce product discovery, typo-tolerant autocomplete, faceted filtering, log search, and permission-aware enterprise RAG retrieval across billions of documents.

**Examples** include MongoDB Atlas Search, Algolia, Elastic Cloud (Elasticsearch), Typesense Cloud, Meilisearch Cloud, Vespa Cloud, Amazon OpenSearch Service, Swiftype (Elastic Site Search), Coveo, and Lucidworks (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship instant typo-tolerant & distributed search engines (Meilisearch, Typesense, OpenSearch, Vespa, Apache Solr, Manticore Search, Quickwit, ZincSearch), foundational indexing libraries (Apache Lucene, Tantivy, Bleve, Xapian), database-native full-text search extensions (ParadeDB `pg_search`, PostgreSQL `tsvector` + `pg_trgm`, SQLite FTS5, DuckDB FTS), and static/client-side & enterprise AI search suites (Pagefind, FlexSearch, Onyx) — ideal for search engineers, backend architects, e-commerce developers, and AI/RAG builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Search](https://mongodb.com)**  
  Fully managed Apache Lucene-powered full-text and hybrid vector search engine embedded directly inside MongoDB Atlas with automatic index sync, fuzzy matching, facets, and autocomplete.

- **[Algolia](https://algolia.com)**  
  Ultra-fast hosted NeuralSearch API uniting typo-tolerant keyword matching, semantic vector retrieval, AI re-ranking, and dynamic merchandising for e-commerce and SaaS apps.

- **[Elastic Cloud (Elasticsearch & Elastic Enterprise Search)](https://elastic.co)**  
  Cloud-hosted distributed search and analytics engine combining BM25 lexical scoring, ELSER sparse vectors, dense k-NN search, and real-time log/document indexing.

- **[Typesense Cloud](https://typesense.org)**  
  Managed cloud hosting for the open-source C++ Typesense search engine offering globally distributed Search Delivery Networks (SDNs), sub-50ms typo tolerance, and built-in vector embeddings.

- **[Meilisearch Cloud](https://meilisearch.com)**  
  Fully managed cloud service for the open-source Rust Meilisearch engine featuring instant search-as-you-type, hybrid semantic search, multi-tenant API keys, and zero-ops scaling.

- **[Vespa Cloud](https://vespa.ai)**  
  Managed big-data serving engine running hybrid lexical BM25, multi-vector ColBERT/dense retrieval, and machine-learned tensor ranking models across billions of documents.

- **[Amazon OpenSearch Service](https://amazon.com)**  
  Fully managed AWS deployment of open-source OpenSearch supporting serverless collections, neural hybrid search pipelines, ultra-warm S3 tiers, and fine-grained security.

- **[Swiftype (Elastic Site Search)](https://swiftype.com)**  
  Hosted site and app search platform featuring automated web crawlers, customizable relevance weighting, synonym management, and real-time search analytics.

- **[Coveo](https://coveo.com)**  
  Enterprise AI relevance and federated search platform delivering personalized, permission-trimmed search and generative answering across commerce, service, and workplace repositories.

- **[Lucidworks](https://lucidworks.com)**  
  Enterprise search and AI discovery platform built on Apache Solr offering hybrid semantic-lexical search, signal-based behavioral ranking, and large-scale catalog merchandising.

## Open-Source GitHub Projects

- **[Meilisearch (`meilisearch/meilisearch`)](https://github.com)**  
  Flagship developer-first open-source search engine written in Rust (Algolia alternative) delivering out-of-the-box sub-50ms typo tolerance, prefix search, faceted filtering, geo-search, and hybrid semantic search.

- **[Typesense (`typesense/typesense`)](https://github.com)**  
  Ultra-fast, in-memory open-source search engine written in C++ featuring instant typo-tolerant lookup, conversational RAG search, dynamic range faceting, JOINs, and Raft high-availability clustering.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com)**  
  Apache 2.0-licensed distributed search and analytics engine forked from Elasticsearch 7.10 supporting petabyte-scale inverted indexes, k-NN vector search, hybrid neural pipelines, and OpenSearch Dashboards.

- **[Vespa (`vespa-engine/vespa`)](https://github.com)**  
  Industrial-strength open-source search and tensor-ranking engine uniting BM25 full-text search, multi-vector ColBERT/dense embeddings, streaming mode, and real-time structured filtering at massive scale.

- **[Apache Solr (`apache/solr`)](https://github.com)**  
  Mature, battle-tested open-source enterprise search platform built on Apache Lucene providing distributed SolrCloud indexing, rich faceting, hit highlighting, spatial search, and dense vector retrieval.

- **[Apache Lucene (`apache/lucene`)](https://github.com)**  
  Foundational, high-performance open-source Java search engine library powering Elasticsearch, OpenSearch, Apache Solr, and MongoDB Atlas Search with Block-Max WAND BM25 and HNSW vector indexes.

- **[Tantivy (`quickwit-oss/tantivy`)](https://github.com)**  
  Blazing-fast open-source full-text search engine library written in Rust (inspired by Apache Lucene) featuring SIMD-accelerated indexing, BM25 scoring, and multi-language bindings (`tantivy-py`).

- **[Quickwit (`quickwit-oss/quickwit`)](https://github.com)**  
  Cloud-native, distributed open-source search engine built on Tantivy in Rust that indexes and searches terabytes of immutable JSON/log/document archives directly on S3/MinIO object storage.

- **[Manticore Search (`manticoresoftware/manticoresearch`)](https://github.com)**  
  High-performance open-source C++ search database (modern Sphinx Search successor) featuring native SQL protocol compatibility, columnar storage, real-time indexes, and vector search with minimal RAM footprint.

- **[ParadeDB (`paradedb/paradedb` - `pg_search`)](https://github.com)**  
  Modern open-source PostgreSQL extension embedding Tantivy BM25 full-text search, custom tokenizers, and faceted aggregations directly inside PostgreSQL tables with zero external ETL sync lag.

- **[PostgreSQL Built-In FTS (`tsvector` + `GIN` + `pg_trgm`)](https://github.com)**  
  Native relational full-text and trigram fuzzy-matching engine built directly into PostgreSQL—providing transactional consistency, multi-language stemming, and `ts_rank` relevance scoring.

- **[SQLite FTS5 (`sqlite/sqlite`) & DuckDB FTS (`duckdb/duckdb`)](https://github.com)**  
  Zero-dependency, embedded open-source BM25 full-text search modules built into SQLite and DuckDB for fast offline mobile/desktop search and analytical Parquet/CSV text querying.

- **[ZincSearch (`zincsearch/zincsearch`) & Bleve (`blevesearch/bleve`)](https://github.com)**  
  Lightweight, single-binary open-source search engine and Go indexing library offering Elasticsearch-compatible ingestion APIs with a tiny memory footprint for resource-constrained deployments.

- **[Onyx (`onyx-dot-app/onyx`)](https://github.com)**  
  Premier open-source Enterprise AI Search and RAG platform (Coveo/Glean alternative) indexing 40+ workplace sources (Google Drive, Slack, SharePoint, Jira, Confluence) with hybrid BM25 + vector retrieval and ACL permission trimming.

- **[Pagefind (`CloudCannon/pagefind`)](https://github.com)**  
  Innovative open-source static search library written in Rust generating chunked WebAssembly search indexes at build time—delivering instant search across massive documentation sites with zero backend server.

- **[FlexSearch (`nextapps-de/flexsearch`) & MiniSearch (`lucaong/minisearch`)](https://github.com)**  
  Ultra-fast, zero-dependency open-source JavaScript full-text search libraries for browser and Node.js applications supporting contextual scoring, prefix matching, and fuzzy tolerances.

- **[Xapian (`xapian/xapian`)](https://github.com)**  
  Veteran, rock-solid open-source probabilistic information retrieval library written in C++ with bindings across Python, PHP, Ruby, Perl, and Java.

- **[OpenSearch Dashboards (`opensearch-project/OpenSearch-Dashboards`)](https://github.com)**  
  Open-source visualization and search workbench for exploring OpenSearch indices, tuning relevance pipelines, and monitoring cluster shard health.

- **[Qdrant (`qdrant/qdrant`) & Weaviate (`weaviate/weaviate`)](https://github.com)**
