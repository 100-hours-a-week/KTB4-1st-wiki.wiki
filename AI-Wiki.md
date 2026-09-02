# API 설계 및 구현 문서

## 목차

1. [API 엔드포인트](#1-api-엔드포인트)
2. [API 상세 명세](#2-api-상세-명세)
3. [서비스 구조 및 연동 관계](#3-서비스-구조-및-연동-관계)
4. [API 호출 테스트](#4-api-호출-테스트)

---

# 1. API 엔드포인트

사용하는 API의 엔드포인트와 기능을 정리한다.

| Method | Endpoint | 기능 |
| --- | --- | --- |
| POST | `/example` | 기능 설명 |
| POST | `/example2` | 기능 설명 |

### 예시

| Method | Endpoint | 기능 |
| --- | --- | --- |
| POST | `/estimate-value` | 상품의 예상 가치를 산정 |
| POST | `/analyze-image` | 상품 이미지에서 정보를 추출 |

---

# 2. API 상세 명세

각 API의 입력값과 출력값을 정리한다.

## 2.1 `POST /example`

### 기능

- API 기능 설명

### Request

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `field1` | string | O | 입력값 설명 |
| `field2` | integer | X | 입력값 설명 |

```json
{
  "field1": "example",
  "field2": 1
}
```

### Response

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `result` | string | 결과 설명 |
| `value` | integer | 결과값 설명 |

```json
{
  "result": "success",
  "value": 1000
}
```

### 예시

`POST /estimate-value`

```json
{
  "title": "햇반",
  "description": "햇반 210g 1개"
}
```

```json
{
  "estimated_value": 1300
}
```

---

# 3. 서비스 구조 및 연동 관계

API가 전체 서비스에서 담당하는 역할과 연동 구조를 설명한다.

## 전체 구조

```text
사용자
 ↓
Frontend
 ↓
Backend
 ↓
AI API Server
 ↓
AI Model / Algorithm
 ↓
Backend
 ↓
Frontend
```

## API 역할

- Backend에서 필요한 데이터를 AI API로 전달한다.
- AI API는 모델이나 알고리즘을 이용해 결과를 생성한다.
- 생성된 결과를 Backend에 반환하여 서비스 기능에 활용한다.

### 예시

`/estimate-value` API는 상품 정보를 전달받아 예상 가치를 계산하고,
계산 결과를 Backend에 반환한다.

---

# 4. API 호출 테스트

구현한 API를 실제로 호출하고 결과를 확인한다.

## 4.1 `POST /example`

### Request

```bash
curl -X POST "http://localhost:8000/example" \
-H "Content-Type: application/json" \
-d '{
  "field1": "example"
}'
```

### Response

```json
{
  "result": "success"
}
```

### 테스트 결과

- HTTP Status: `200 OK`
- 결과: 정상 동작

### 예시

```bash
curl -X POST "http://localhost:8000/estimate-value" \
-H "Content-Type: application/json" \
-d '{
  "title": "햇반",
  "description": "햇반 210g 1개"
}'
```

```json
{
  "estimated_value": 1300
}
```

- HTTP Status: `200 OK`
- 결과: 정상 동작