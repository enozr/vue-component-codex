# 可观测性模块接口草案（REST）

本文档为云平台可观测性模块的接口草案，覆盖指标、日志、Trace、告警、通用查询与鉴权/限流约定，供前后端对齐与接口评审使用。

## 1) 约定与规范

### 1.1 基础约定
- Base URL: `/api/observability`
- 时间戳：Unix 秒（`number`）
- ID：全局唯一字符串（`string`）
- 语言：支持 `Accept-Language`

### 1.2 认证与权限
- 认证：`Authorization: Bearer <token>`
- 权限：通过 RBAC 控制资源级访问

### 1.3 分页协议
- Cursor 分页
- Request: `page: { size: number, cursor?: string }`
- Response: `next_cursor: string | null`

### 1.4 错误码格式（建议）
```json
{
  "error": {
    "code": "OBS_4001",
    "message": "Invalid time range",
    "details": "start must be < end"
  }
}
```

## 2) 通用查询结构

### 2.1 请求结构
```json
{
  "timeRange": {"start": 1737513600, "end": 1737600000},
  "filters": [{"key": "service", "op": "=", "value": "gateway"}],
  "groupBy": ["instance"],
  "aggregate": "avg",
  "interval": "1m"
}
```

### 2.2 返回结构
```json
{
  "meta": {"unit": "%", "interval": "1m"},
  "series": [
    {"name": "instance=i-01", "points": [{"ts": 1737513600, "value": 31.2}]}
  ],
  "labels": {"instance": ["i-01", "i-02"]}
}
```

## 3) 指标（Metrics）

### 3.1 查询时序数据
- `POST /api/observability/metrics/query`

Request:
```json
{
  "metric": "cpu_usage",
  "timeRange": {"start": 1737513600, "end": 1737600000},
  "filters": [{"key": "service", "op": "=", "value": "gateway"}],
  "groupBy": ["instance"],
  "aggregate": "avg",
  "interval": "1m"
}
```

Response:
```json
{
  "meta": {"unit": "%", "interval": "1m"},
  "series": [
    {"name": "instance=i-01", "points": [{"ts": 1737513600, "value": 31.2}]}
  ],
  "labels": {"instance": ["i-01", "i-02"]}
}
```

### 3.2 指标目录
- `GET /api/observability/metrics/catalog`

Response:
```json
{
  "items": [
    {"metric": "cpu_usage", "unit": "%", "labels": ["instance", "service"]}
  ]
}
```

## 4) 日志（Logs）

### 4.1 日志检索
- `POST /api/observability/logs/search`

Request:
```json
{
  "query": "error AND timeout",
  "timeRange": {"start": 1737513600, "end": 1737600000},
  "filters": [{"key": "service", "op": "=", "value": "orders"}],
  "page": {"size": 50, "cursor": "abc"}
}
```

Response:
```json
{
  "items": [
    {
      "log_id": "l-01",
      "timestamp": 1737513600,
      "level": "ERROR",
      "message": "request timeout",
      "fields": {"host": "h-1", "trace_id": "t-01"}
    }
  ],
  "next_cursor": "def"
}
```

### 4.2 日志 Tail（可选）
- `POST /api/observability/logs/tail`

Request:
```json
{
  "query": "level:ERROR",
  "timeRange": {"start": 1737513600, "end": 1737513660}
}
```

Response:
```json
{
  "stream": "wss://...或 SSE"
}
```

## 5) Trace（分布式追踪）

### 5.1 Trace 搜索
- `POST /api/observability/traces/search`

Request:
```json
{
  "timeRange": {"start": 1737513600, "end": 1737600000},
  "filters": [{"key": "service", "op": "=", "value": "checkout"}],
  "duration": {"gte": 200, "lte": 2000},
  "page": {"size": 50, "cursor": "abc"}
}
```

Response:
```json
{
  "items": [
    {
      "trace_id": "t-01",
      "duration": 932,
      "start_time": 1737513600,
      "service": "checkout",
      "status": "ERROR"
    }
  ],
  "next_cursor": "def"
}
```

### 5.2 Trace 详情
- `GET /api/observability/traces/{trace_id}`

Response:
```json
{
  "trace_id": "t-01",
  "spans": [
    {
      "span_id": "s-01",
      "parent_id": "",
      "name": "HTTP GET /api/orders",
      "duration": 120,
      "tags": {"http.status": 200}
    }
  ]
}
```

## 6) 告警（Alerts）

### 6.1 告警规则
- `GET /api/observability/alerts/rules`
- `POST /api/observability/alerts/rules`
- `PUT /api/observability/alerts/rules/{id}`
- `DELETE /api/observability/alerts/rules/{id}`

Rule Request:
```json
{
  "name": "cpu high",
  "metric": "cpu_usage",
  "condition": ">",
  "threshold": 80,
  "window": "5m",
  "severity": "P1",
  "filters": [{"key": "service", "op": "=", "value": "gateway"}]
}
```

### 6.2 告警事件查询
- `POST /api/observability/alerts/events/search`

Request:
```json
{
  "timeRange": {"start": 1737513600, "end": 1737600000},
  "filters": [{"key": "status", "op": "=", "value": "FIRING"}],
  "page": {"size": 50, "cursor": "abc"}
}
```

Response:
```json
{
  "items": [
    {
      "alert_id": "a-01",
      "status": "FIRING",
      "start_time": 1737513600,
      "end_time": null,
      "labels": {"service": "gateway"}
    }
  ],
  "next_cursor": "def"
}
```

## 7) 限流与审计建议

### 7.1 限流
- 读请求：100 rps / 用户（可调）
- 写请求：20 rps / 用户（可调）
- 对日志检索与 trace 查询加重限流

### 7.2 审计
- 记录：请求人、查询条件、时间范围、结果大小
- 用于排查资源/成本问题
