# docmesh-kbms-api Wiki

`docmesh-kbms-api`의 public REST API와 실행 예제를 source revision까지
추적할 수 있도록 정리한 문서다.

## Current contract

| 항목 | 값 |
| --- | --- |
| API version | `0.1.0` |
| Source branch | `kbms-v0.1.0` |
| Source revision | [`09d8edb1c62eb69575a432b6e950553bea11d46b`](https://github.com/kyundae-kim/docmesh-kbms-api/commit/09d8edb1c62eb69575a432b6e950553bea11d46b) |
| Runtime version check | `GET /openapi.json` → `info.version` |

## 문서

- [API v0.1.0 — endpoint contract와 traceability matrix](API)
- [Examples v0.1.0 — curl 기반 실행 예제](Examples)

현재 API 경로에는 `/v1` prefix가 없으므로, 경로가 아니라 `openapi.json`의
`info.version`과 위 immutable source revision을 함께 사용해 계약 버전을
식별한다.
