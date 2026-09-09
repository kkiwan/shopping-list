# 쇼핑 리스트

필요한 물건을 추가하고 장 볼 때 체크하는 간단한 쇼핑 리스트 웹앱.

## 기술 스택

- 순수 HTML / CSS / JavaScript (단일 `index.html`)
- [Supabase](https://supabase.com/) — `shopping_items` 테이블에 항목 저장
- Vercel 정적 호스팅 (GitHub 연동 자동 배포)

## 데이터 모델

`shopping_items` 테이블:

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | uuid (PK) | `gen_random_uuid()` 기본값 |
| `text` | text | 항목 이름 |
| `checked` | boolean | 체크 여부 (기본 `false`) |
| `created_at` | timestamptz | 생성 시각 (정렬 기준) |

## 로컬 실행

정적 파일이라 아무 정적 서버로 열면 됩니다.

```bash
python3 -m http.server 8000
# http://localhost:8000
```
