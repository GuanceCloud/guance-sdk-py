# guance-openapi-sdk

Python SDK for Guance OpenAPI. The generated client groups public OpenAPI endpoints by module and handles URL building, `DF-API-KEY` authentication, JSON serialization, response envelopes, and SDK errors.

## Install locally

```bash
python3.11 tools/openapi_sdk/generate.py --target python
python3.11 -m pip install -e ../guance-sdk-py
```

## Create a client

```python
from guance_openapi_sdk import Client

client = Client(
    api_key="YOUR_DF_API_KEY",
    base_url="https://openapi.guance.com",
    timeout=30,
    headers={"X-Source": "internal-tool"},
)
```

`DF-API-KEY` is added automatically. Business calls normally only pass `path`, `query`, `body`, and optional extra `headers`.

## List data

```python
resp = client.board.list(query={"pageIndex": 1, "pageSize": 10})
print(resp.content)
print(resp.trace_id)
```

## Path parameters

```python
resp = client.board.get(path={"dashboard_uuid": "dsbd_xxxx32"})
print(resp.content)
```

## POST body

```python
resp = client.workspace.modify(body={"name": "demo workspace"})
print(resp.success)
```

## Query data with a typed content model

```python
from guance_openapi_sdk import QueryDataContent

resp = client.query_data.query_data_v1(body={
    "queries": [
        {
            "qtype": "dql",
            "query": {
                "q": "M::`cpu`:(avg(`usage_idle`))",
                "timeRange": [1708911106000, 1708912906999],
                "interval": 10,
                "maxPointCount": 720,
                "tz": "Asia/Shanghai",
            },
        }
    ],
    "fieldTagDescNeeded": False,
})

content: QueryDataContent = resp.content
for item in content.data:
    for series in item.series:
        for row in series.values:
            print(dict(zip(series.columns, row)))
```

## Error handling

```python
from guance_openapi_sdk import ApiError

try:
    client.board.list(query={"pageIndex": 1, "pageSize": 10})
except ApiError as error:
    print(error.status)
    print(error.error_code)
    print(error.trace_id)
    print(error.envelope)
```
