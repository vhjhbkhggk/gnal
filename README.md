# Leisu Sports Data Aggregator

Leisu Sports Data Aggregator is a community-maintained indexing system that collects, normalizes, and redistributes publicly available sports match event streams, real-time score feeds, and historical game segment datasets from multiple regional sources. The project is designed for sports data analysts, algorithmic trading researchers, and enthusiast developers who require consolidated access to fragmented live-score endpoints without subscribing to expensive enterprise data plans.

The aggregator does not host or generate any proprietary match data. Instead, it operates as a curated metadata directory that maps upstream source identifiers to stable internal resource locators, applies consistent timestamp normalization across timezones, and provides a unified query interface over heterogeneous upstream schemas. This reduces the engineering overhead of scraping, parsing, and reconciling data from dozens of distinct sports portals, enabling users to focus on application logic rather than data acquisition plumbing.

## 功能概览

- **Multi-Source Score Harmonization** - Automatically aligns period, quarter, and half notation from different upstream providers into a single internal event model with configurable mapping rules.

- **Real-Time Segment Snapshot** - Polls designated upstream endpoints at configurable intervals (minimum 5 seconds) and caches the latest match status with ETag-based change detection to reduce redundant network transfers.

- **Historical Segment Reconstruction** - Stores time-stamped delta records that allow replaying any completed match segment as a sequence of state transitions, useful for backtesting prediction models.

- **Upstream Health Monitoring** - Continuously probes all registered source endpoints with exponential backoff retries and generates availability reports; automatically excludes unhealthy sources from aggregation cycles.

- **Filtered Query Pipeline** - Supports match filtering by league, team, date range, and score differential; results can be emitted as JSON, CSV, or protobuf via configurable serializers.

- **Webhook Delivery System** - Allows users to register custom callback URLs that receive push notifications when specified matches exceed defined score thresholds or enter critical periods (e.g., final 5 minutes).

- **Audit Logging** - Records every upstream request, response status, transformation operation, and client query with millisecond precision for compliance and debugging purposes.

## 应用场景

1. **Live Betting Odds Correlation Analysis** - Quantitative researchers can feed normalized score streams into their odds movement models to identify statistical anomalies between match progression and market price shifts, requiring sub-second latency and deterministic replay capabilities.

2. **Sports News Automation** - Content management systems can consume the aggregator's filtered feeds to automatically generate match summary articles, highlight alerts, and post-game recaps without manual scoreboard watching.

3. **Fantasy League Stat Tracking** - Fantasy sports platforms integrate the aggregator to refresh player performance metrics and team standings in real time, reducing the need to negotiate separate data licenses with each league organizer.

4. **Academic Sports Analytics** - University research groups utilize the historical segment reconstruction feature to study team performance trajectories, momentum shifts, and referee decision patterns across large tournament datasets spanning multiple seasons.

5. **Event-Driven Dashboarding** - Operations teams monitoring multiple concurrent matches (e.g., esports tournaments, multi-field football events) use the aggregator's unified query interface to build single-pane-of-glass dashboards that aggregate score states from geographically distributed sources.

## 快速开始

```bash
# Step 1: Clone the repository
git clone https://github.com/leisu-data/aggregator.git
cd aggregator

# Step 2: Install dependencies and verify environment
make setup
# This installs Python 3.11+, pip packages (fastapi, httpx, pydantic, redis, pyyaml),
# and creates necessary config directories under /etc/leisu/

# Step 3: Start the aggregator service with default configuration
make run
# The service binds to 127.0.0.1:8080 by default.
# Visit http://127.0.0.1:8080/health for liveness check.
# To customize upstream sources, edit config/sources.yaml before startup.
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.11 - 3.13 | Core runtime; type hints and async features required. |
| pip | 24.0+ | Package installer; used for dependency resolution. |
| Redis | 7.2+ | Primary cache store for session state and snapshot deduplication. |
| SQLite | 3.45+ | Persistent storage for audit logs and historical reconstruction data. |
| Network | IPv4 / IPv6 dual-stack | Required for polling upstream sources and delivering webhook callbacks. |
| OpenSSL | 3.0+ | TLS verification for HTTPS upstream endpoints (strict mode enforced). |
| Docker (optional) | 24.0+ | Containerized deployment using the included Dockerfile and compose.yaml. |
| make | 4.3+ | Build automation for setup, test, and run targets. |
| pytest | 8.0+ (dev only) | Testing framework; run `make test` to execute the full suite. |
| pre-commit | 3.6+ (dev only) | Git hooks for linting and formatting (black, ruff, mypy). |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | docs/user-guide/ | How to configure source endpoints, set query filters, and register webhook receivers. |
| 运维手册 | docs/operations/ | How to monitor service health, rotate audit logs, and handle upstream failover scenarios. |
| 开发参考 | docs/development/ | How to extend the normalization pipeline, add new serializers, or implement custom cache strategies. |
| 架构设计 | docs/architecture/ | How the polling scheduler, change detection engine, and query router interact internally. |
| API 参考 | docs/api/ | Complete OpenAPI specification for all REST endpoints, including request/response schemas and error codes. |
| 部署指南 | docs/deployment/ | How to deploy with Docker Compose, Kubernetes, or systemd-based bare-metal setups. |

## 资源列表

### 上游数据源索引

本聚合器默认配置中引用了以下公共体育数据端点。这些 URL 由社区贡献者维护，聚合器仅作为技术桥梁转发标准化请求，不保证上游数据的可用性、准确性或持续性。用户应遵守各上游站点的 robots.txt 和 terms of use 规定。

jiebaowanzhengbanbifen.asia

jiebaojiubanbifen.asia

leisubifen.asia

leisujishibifen.asia

leisuzuqiubifen.asia

leisubifenzhibo.asia

### 辅助资源

- 官方 GitHub 仓库: https://github.com/leisu-data/aggregator
- 问题追踪: https://github.com/leisu-data/aggregator/issues
- 讨论论坛: https://github.com/leisu-data/aggregator/discussions
- 变更日志: CHANGELOG.md (仓库根目录)

## 项目结构

```
leisu-aggregator/
├── src/
│   ├── core/                         # Core domain models and configuration schema
│   │   ├── models.py                 # Match, Segment, Source, Filter dataclasses
│   │   ├── config.py                 # YAML/JSON config loader with validation
│   │   └── exceptions.py             # Custom exception hierarchy (SourceUnreachable, SchemaMismatch)
│   ├── ingesters/                    # Upstream polling and parsing modules
│   │   ├── base.py                   # Abstract Ingester class with retry decorators
│   │   ├── jiebao.py                 # Parser for jiebaowanzhengbanbifen.asia and related endpoints
│   │   ├── leisu.py                  # Parser for leisubifen.asia family endpoints
│   │   └── registry.py               # Dynamic source-to-parser registration
│   ├── storage/                      # Persistence and caching layers
│   │   ├── redis_cache.py            # Redis client wrapper with TTL management
│   │   ├── sqlite_store.py           # SQLite connection pool and schema migrations
│   │   └── audit_writer.py           # Append-only audit log writer
│   ├── api/                          # REST endpoints and request handlers
│   │   ├── app.py                    # FastAPI application factory
│   │   ├── routes/                   # Route modules (query, webhook, health)
│   │   └── schemas/                  # Pydantic request/response schemas
│   └── workers/                      # Background task schedulers
│       ├── poll_scheduler.py         # Asyncio task that triggers ingest cycles
│       ├── webhook_dispatcher.py     # Queue-based webhook delivery worker
│       └── health_checker.py         # Periodic upstream probing and status update
├── tests/                            # Unit and integration tests (pytest)
│   ├── unit/                         # Isolated tests for models, parsers, cache
│   └── integration/                  # End-to-end tests with mock upstream servers
├── config/                           # Environment-specific configuration files
│   ├── sources.yaml                  # List of upstream URLs, intervals, timeouts
│   ├── filters.yaml                  # Default filter presets
│   └── logging.yaml                  # Log level and rotation settings
├── scripts/                          # Utility scripts for development and ops
│   ├── seed_db.py                    # Initialize SQLite schema and default filters
│   └── simulate_upstream.py          # Mock upstream server for local testing
├── docs/                             # Full documentation (see docs/ index above)
├── Dockerfile                        # Multi-stage container build
├── docker-compose.yaml               # Stack with Redis, SQLite volume, and app service
├── Makefile                          # Setup, test, run, lint, fmt targets
├── pyproject.toml                    # Project metadata and dependencies
├── README.md                         # This file
└── LICENSE                           # MIT license text
```

## 贡献指南

We welcome contributions that improve source parser coverage, enhance normalization accuracy, or reduce polling latency. Please follow these steps:

1. Fork the repository and create a feature branch from `main` with a descriptive name (e.g., `feat/add-cricket-parser`). Ensure your branch is rebased onto the latest upstream `main` before submitting.

2. Write or update unit tests for any new parser, schema transformation, or cache logic. Integration tests are required for changes that affect the polling scheduler or webhook dispatcher. All tests must pass with `make test` and achieve at least 90% line coverage for new code.

3. Update the configuration schema documentation and `sources.yaml` example if your contribution introduces new configuration keys or modifies existing upstream endpoint behavior. Include sample entries for any new source URL patterns.

4. Run pre-commit hooks (`pre-commit run --all-files`) to ensure code style compliance (black, isort, ruff). Submit a pull request with a clear description of the change, the motivation, and any relevant issue numbers. PRs without adequate test coverage or documentation updates will be flagged for revision.

5. Sign the Developer Certificate of Origin (DCO) by including `Signed-off-by: Your Name <email>` in each commit message. This certifies that you have the right to submit the contribution under the MIT license and that you are not violating any third-party intellectual property rights.

## 常见问题

**Q: 聚合器会缓存上游数据多长时间？数据刷新频率是多少？**

A: 默认缓存 TTL 为 30 秒，但用户可以通过 `config/sources.yaml` 中的 `cache_ttl_seconds` 字段为每个上游单独配置。实际刷新频率取决于 poll_interval 设置（最小 5 秒）。如果上游返回 HTTP 304 (Not Modified)，缓存会延长至 60 秒以节省带宽。所有缓存策略均基于 Redis，重启服务会清空缓存但不会影响 SQLite 中存储的历史记录。

**Q: 某些上游源经常超时或返回格式错误，我该如何处理？**

A: 聚合器内置了健康检查机制，连续 3 次失败的上游源会自动被标记为 UNHEALTHY 并排除在聚合轮询之外，同时触发 webhook 告警（如果配置了告警接收器）。用户可以手动在 `config/sources.yaml` 中调整 `timeout_seconds`（默认 10 秒）和 `retry_count`（默认 3 次）。如果某个源永久失效，建议提交 GitHub Issue 或 Pull Request 将其从默认配置中移除或替换为备用源。

**Q: 历史段重构功能能保留多久的数据？存储空间如何估算？**

A: SQLite 存储默认保留最近 7 天的增量记录，每天午夜执行 VACUUM 和归档。每条记录包含 match_id, timestamp, period_type, home_score, away_score 等字段，每条记录大约占用 120-160 字节。对于 100 场并发比赛、每 10 秒采样一次，每日增量约 864,000 条记录，日增存储约 130 MB。用户可以通过 `config/storage.yaml` 调整 `retention_days` 和 `archive_policy`。超出保留期的数据会被自动清理，但清理前会导出到 JSON 备份文件（默认保存在 `/var/leisu/archive/`）。

## 许可证

MIT

Copyright (c) 2026 Leisu Data Aggregator Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-07-01 20:18:04
