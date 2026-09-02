# AI API 설계 및 구현 문서

## 1. 개요

### 1.1 목적

물물교환 서비스에서 사용자가 등록한 상품 정보를 기반으로
상품의 예상 시장 가치를 산정하기 위한 AI API를 제공한다.

LLM은 상품 분석 및 가격 정보 탐색을 담당하고,
알고리즘은 수집된 가격 데이터를 기반으로 최종 가치를 계산한다.

---

# 2. API 엔드포인트 목록

| Method | Endpoint | 기능 |
| --- | --- | --- |
| POST | `/estimate-value` | 상품 정보를 분석하여 예상 가치를 산정 |
| POST | `/analyze-image` | 상품 이미지를 분석하여 상품 정보를 추출 |
| POST | `/generate-message` | 사용자 성향을 바탕으로 거래 메시지를 생성 |

---

# 3. API 상세 명세

## 3.1 `POST /estimate-value`

### 기능

사용자가 입력한 상품 제목과 설명을 분석하고,
상품의 가격 정보를 검색하여 예상 거래 가치를 계산한다.

---

### Request

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `title` | string | O | 상품 제목 |
| `description` | string | O | 상품 설명 |

### Request 예시

```json
{
  "title": "햇반",
  "description": "햇반 210g 1개입니다."
}
```

---

### Response

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `product_name` | string | 분석된 상품명 |
| `estimated_value` | integer | 예상 상품 가치 |
| `unit` | string | 가격 기준 단위 |
| `confidence` | string | 산정 결과 신뢰 수준 |

### Response 예시

```json
{
  "product_name": "CJ 햇반 210g",
  "estimated_value": 1300,
  "unit": "1개",
  "confidence": "high"
}
```

---

### 처리 과정

1. 상품 제목과 설명을 입력받는다.
2. LLM이 상품명, 브랜드, 규격, 수량을 분석한다.
3. 상품 가격 정보를 검색한다.
4. 묶음 상품의 경우 개당 가격으로 환산한다.
5. 이상 가격 데이터를 제거한다.
6. 정상 가격들의 평균 또는 대표 가격을 계산한다.
7. 최종 예상 가치를 반환한다.

---

# 4. 서비스 전체 구조 및 연동 관계

```text
사용자
 ↓
Frontend
 ↓
Backend
 ↓
AI API
 ├─ 상품 정보 분석
 ├─ 가격 검색
 └─ 가치 계산 알고리즘
 ↓
Backend
 ↓
Frontend
```

```mermaid
flowchart LR

    User[사용자]
    FE[Frontend]
    BE[Backend]
    API[AI API]
    LLM[LLM]
    Search[Web Search]
    Algorithm[Value Algorithm]

    User --> FE
    FE --> BE
    BE --> API

    API --> LLM
    LLM --> Search
    Search --> API

    API --> Algorithm
    Algorithm --> API

    API --> BE
    BE --> FE
```

### API의 역할

`/estimate-value` API는 일반 Backend에서 직접 처리하기 어려운
상품 의미 분석 및 가격 정보 수집을 담당한다.

Backend는 상품 정보를 AI API에 전달하고,
AI API에서 반환한 예상 가치를 상품 등록 및 교환 가치 비교 기능에 활용한다.

---

# 5. API 호출 테스트

## 호출 예시

```bash
curl -X POST "http://localhost:8000/estimate-value" \
-H "Content-Type: application/json" \
-d '{
  "title": "햇반",
  "description": "햇반 210g 1개입니다."
}'
```

## 실제 응답 예시

```json
{
  "product_name": "CJ 햇반 210g",
  "estimated_value": 1300,
  "unit": "1개",
  "confidence": "high"
}
```

## 테스트 결과

| 항목 | 결과 |
| --- | --- |
| HTTP Status | 200 |
| 상품 정보 분석 | 성공 |
| 가격 검색 | 성공 |
| 개당 가격 환산 | 성공 |
| 최종 가치 계산 | 성공 |
| Response Schema | 정상 |