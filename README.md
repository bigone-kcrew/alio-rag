# ALIO RAG

공공기관 **ALIO 공시 문서**(경영공시·기관 내규·단체협약)와 **근거 법령**을 AI 도구에서 조문(청크) 단위로 검색하는 RAG 서비스와 MCP 서버의 설계·구현 공개 저장소입니다.

> 이 저장소는 **문서와 공개용 소스**만 담습니다. 수집한 문서, 변환 결과, DB 덤프, 임베딩 벡터, 평가용 질의·정답 데이터는 **포함하지 않습니다.**
> 이 프로젝트는 **비상업 프로젝트**입니다. 법률·행정 자문이 아닙니다.

- 서비스 안내와 접속 키 신청: <https://mcp.k-union.kr/alio/>
- MCP 엔드포인트: `https://mcp.k-union.kr/alio/mcp` (Streamable HTTP, 접속 키 필요)
- 읽기 전용 · 공공데이터 기반 · 키 신청형 · 베타

## 한눈에 보기

### 규모

2026-12-24 기준 집계입니다(정의: 문서 = `documents` 행, 조문·청크 = `articles` 행, 벡터 = 코퍼스별 고유 `text_hash` 합, 공시대상 355곳 기준). 최신 수치는 [서비스 안내 페이지](https://mcp.k-union.kr/alio/)의 «자료 현황» 탭에서 매일 갱신됩니다(공시 항목별 문서 수 포함).

| 코퍼스 | 내용 | 문서 | 조문·청크 | 벡터 |
|---|---|---:|---:|---:|
| 경영공시 | ALIO 경영공시 자료와 첨부 문서 | 619,781 | 8,899,477 | 4,911,948 |
| 기관 내규 | 취업규칙·인사·보수 규정 등 | 45,510 | 2,169,394 | 1,837,325 |
| 단체협약 | 단체협약·신구대조표 | 21,323 | 467,828 | 161,154 |
| 법령 | 근거 법령(연혁 포함, 법제처) | 3,730 | 561,948 | 66,682 |
| **합계** | | **690,344** | **12,098,647** | **6,977,109** |

- 법령은 현행 정본과 2015년 이후 연혁을 함께 담습니다. 판본 상태는 `documents.meta.edition_status` 로 구분합니다.
- 국가과학기술연구회 소관 출연연 23곳(공공기관 지정 해제, 355곳과 별개)은 별도 범위(`scope=extra`)이며 문서 4,518 · 청크 179,231 · 벡터 172,073입니다. 기본 검색에서는 제외되고 `search_extra` 로만 검색합니다.
- 벡터가 청크보다 적은 이유: 본문이 같은 청크는 `text_hash` 로 벡터를 공유합니다. `article_embeddings` 전체 행(7,268,205)은 출연연 벡터와 현재 청크에 연결되지 않은 임베딩(고아)까지 포함하므로 위 합계와 다릅니다.
- 수치는 매일 증분 반영으로 달라집니다.
- 검색 DB 는 **PostgreSQL 19.0 · pgvector 1.0.0 · pg_bigm 1.2** 입니다(2026-12-19 업그레이드). 테이블 확장·인덱스·측정값은 [docs/12](docs/12_tables_indexes_platform.md)에 있습니다.

### 구조

```mermaid
flowchart LR
  A["① 수집<br/>ALIO 공개 목록·상세·API<br/>법제처 법령 API<br/>하루 3회 슬롯"] --> B["② 변환<br/>kordoc(+OCR)<br/>→ Markdown"]
  B --> C["③ 적재<br/>조문 파싱·청킹<br/>PostgreSQL"]
  C --> D["④ 임베딩<br/>bge-m3 1024차원<br/>로컬 GPU"]
  D --> E["⑤ 색인<br/>pgvector HNSW<br/>(공시 비트·그 외 halfvec)<br/>pg_bigm·pg_trgm"]
  E --> F["⑥ 서빙<br/>MCP 14개 도구<br/>키·한도·마스킹"]
  F --> G["⑦ 평가<br/>골든셋·A/B<br/>레드팀"]
```

자세한 흐름은 [docs/01_overview.md](docs/01_overview.md)에 있습니다.

### MCP 도구 14개

| 도구 | 용도 |
|---|---|
| `search_corpus` | 조문 검색(키워드·의미·하이브리드, 판본·시점·항목·기간 필터) |
| `get_document` | 문서 메타(판본·효력)와 조문 목록 |
| `get_article` | 특정 조문 전문 |
| `count_institutions` | 본문에 문구가 나오는 기관 수를 DB 에서 직접 집계 |
| `search_extra` | 출연연 23곳의 내규 검색 |
| `list_catalog` | 필터에 넣을 기관·부처·유형·항목·사례 코드·SQL 가이드 조회 |
| `compare_documents` | 두 문서를 조문 번호로 짝지어 개정·신설·삭제 비교 |
| `get_series` | 공시 회차 또는 판본 연혁을 시간순으로 조회 |
| `get_related` | 조문이 인용하는/인용되는 조문(근사), 단체협약↔기관 내규 명시 인용 연결(`cross`) |
| `structured_query` | 구조화 표(임직원 수·신입사원 초임·채용·징계·지적·업무추진비·계약 등)를 DB 에서 직접 조회 |
| `scan_documents` | 필터한 문서 집합 본문 전체에서 용어를 찾는 느린 서버측 grep |
| `find_citing` | 법령(·조문)을 인용하는 기관 내규·단체협약 조문 역조회(기관 단위 목록, 순위·빈도 아님). 2홉 사슬(`hops=2`)·조문별 기관 수 요약(`view`) |
| `find_cases` | 다기관 사례 카드(감사·이사회·노사·평가) 검색 |
| `query_sql` | 공개용 읽기 전용 뷰에 대한 SELECT 만 허용하는 SQL |

인자·응답·한계·사용 예는 [docs/07_mcp_tools.md](docs/07_mcp_tools.md)에 있습니다. 서버 코드의 `tools/list` 응답에서 직접 추출해 대조했습니다([CHECKLIST.md](CHECKLIST.md)).

## 최근 변경 (2026-12-17 ~ 12-24)

- **검색 품질(12-23)**: 조번호 질의 결함 수정, 법령 로컬 리랭크, 공시 항목 페이지 보강, 질의 속 연도·날짜 표기 반영, 범위 밖 기관 안내. test 기준 놓침(fail@10)이 semantic 15.1 → 5.6%, 공시 13 → 0%, 법령 28 → 9%로 줄었습니다([docs/06](docs/06_search_serving.md#5b-검색-품질-개선2026-12-23)).
- **본문 수록 결함 수정(12-23)**: 장 머리 뒤·첫 조 앞의 글이 청크에서 빠지던 결함(법령 약 3.5M·내규 3.3M·단협 1.5M자)과 부칙 인식을 고쳐 12-24 에 4,557문서를 다시 적재했습니다.
- **변환기 kordoc 4.26.5(12-23)**: OCR 약 5.7배 빨라짐. 옛 버전 텍스트 PDF 는 12-26 부터 하루 조금씩 교체합니다(단협·내규 먼저).
- **법령 시점 본문 교정(12-20)**: 법령 판 3,587개를 법제처 시점 본문과 전수 대조해, 다른 211판(976조문)을 그 시행일의 본문으로 바꿨습니다. 적재 때마다 판 기간을 «다음 판 시행일» 규칙으로 다시 계산합니다.
- **PG19 튜닝(12-20)**: 병렬 autovacuum(워커 2), `maintenance_io_concurrency` 100, `wal_compression`, 조문 표 autovacuum 기준 등. 조문 표 자동 VACUUM 이 병렬 워커 2개로 150초에 끝났습니다.
- **업그레이드 효과**: 같은 진단 도구로 기관 지정 공시 의미검색을 다시 재니 9.5~13.8초 → 0.7~3.8초(정확도 1.0)였습니다.
- **DB 업그레이드**: PostgreSQL 18.7 → 19.0, pgvector 0.8.7 → 1.0.0. 복원 사본에서 기록 호출 314건·골든셋·정확도를 비교해 회귀가 없음을 확인한 뒤 올렸습니다.
- **기관 지정 경영공시 의미검색 속도**: 임베딩 표에 비트 열(`bits bit(1024)`)을 더해, 큰 기관 5곳 시험에서 5~15초 → 2~8초가 됐습니다. 상위 20건 결과는 같습니다.
- **의미검색 인덱스**: 공시 HNSW `ef_construction` 64 → 128 재빌드와 `bits` 전용 인덱스 전환, 내규 HNSW 128 → 256. 서비스 경로 정확도(recall@100) 공시 0.974 · 내규 0.981 · 단협 0.996 · 법령 0.995 · 출연연 0.979.
- **GIN 인덱스 11개 재생성**, 임베딩 표 autovacuum 기준 조정.
- **공시 표 값 정정**: 신입사원 초임(20601)·임직원 수(20201) 키 오류를 고쳤고, `structured_query` 에서 «초임» 으로 찾을 수 있습니다.
- **판본·효력**: `as_of` 를 법령·내규 모두 시행 구간으로 고르고(단협·공시는 현행만 + 안내), 내규 부칙 시행일·다른 규정 부칙에 의한 폐지, 단협 연도별 중복 현행, 법령 판본 구간을 바로잡았습니다. 임원 임기 만료(`term_expired`)·`period=latest` 제목 연도 경고를 붙입니다.
- **인용**: `find_citing` 에 2홉 조문 사슬(`hops=2`)과 조문별 기관 수 요약(`view=summary|both`), `get_related`·`get_document` 에 단체협약↔기관 내규 명시 인용 연결(`cross`·`include_cross_links`)을 더했습니다.
- 자세한 내용과 측정값은 [docs/12](docs/12_tables_indexes_platform.md)에 있습니다.

## 문서 목차

| 문서 | 내용 |
|---|---|
| [01_overview](docs/01_overview.md) | 전체 구조와 데이터 흐름 |
| [02_collection](docs/02_collection.md) | 수집 원리: 슬롯, 페이싱, 원장, 법령, 한계 |
| [03_conversion](docs/03_conversion.md) | 변환 원리: kordoc, OCR, GFM 표, 재변환·실패 정책 |
| [04_load_embedding](docs/04_load_embedding.md) | 조문 파싱, 청킹, 임베딩, HNSW, 일일 델타, 정합성 |
| [05_database](docs/05_database.md) | DB 스키마·인덱스·뷰·롤·마스킹·함정 |
| [06_search_serving](docs/06_search_serving.md) | 검색 모드, 융합, 재랭크, 판본·시점, 서빙 가드 |
| [07_mcp_tools](docs/07_mcp_tools.md) | MCP 도구 14개 상세 |
| [08_structured_cases_sql](docs/08_structured_cases_sql.md) | 구조화 조회, 사례 카드, `query_sql` 정책 |
| [09_evaluation](docs/09_evaluation.md) | 평가 방법론과 결과(한계 포함) |
| [10_operations](docs/10_operations.md) | 일일 체인, 알림, 키·한도, 마스킹·등급, 롤백 |
| [11_lessons_pitfalls](docs/11_lessons_pitfalls.md) | 함정과 교훈 |
| [12_tables_indexes_platform](docs/12_tables_indexes_platform.md) | 테이블 확장(`bits` 열·트리거), 인덱스, 측정값, PostgreSQL 19 업그레이드, 알려진 한계 |
| [NOTICE.md](NOTICE.md) | 데이터 출처와 이용 조건 확인 필요 사항 |

## 소스 (`src/`)

| 폴더 | 내용 |
|---|---|
| `src/serving/` | MCP 서버(stdio·HTTP), 검색, 구조화 조회, 사례 카드, 법령 역조회(`find_citing`), 질의 속 기관명 추출, `query_sql`, 마스킹, 재랭크, 질의 로그 |
| `src/pipeline/` | 조문 파서·청커, 적재, 임베딩 클라이언트·입력 정의, HNSW 스크립트, 적재 전 게이트 |
| `src/extraction/` | 구조화 추출기(공시 표 필드, 업무추진비·소송·이사회·기부, 계약, 징계, 지적) |
| `.env.example` | 환경변수 **이름만**(값 없음) |

- 허용 목록(allowlist) 방식으로 복사했고, 비밀값·내부 주소·절대경로를 제거했습니다.
- 데이터 파일(기관명 별칭, 항목 카탈로그, 동의어, SQL 가이드, 사례 카드 설정 등 JSON)은 넣지 않았습니다. 해당 모듈은 파일이 없을 때의 기본 동작으로 시작합니다(일부 기능은 꺼집니다).
- 수집기는 별도 오픈소스 저장소 **crawl4alio**(MIT)로 공개되어 있어 복사하지 않았습니다. 저장소 주소는 이 초안에서 확인하지 못했습니다(미확인).
- **인증·등급 판정·키 한도·클라이언트 IP·질의 로그 모듈(`auth_tier`·`key_limits`·`client_ip`·`qlog`)은 공개 범위에서 제외했습니다.** 해당 동작은 `docs/10_operations.md` 에 구조만 설명합니다. 이 때문에 `src/serving` 의 일부 파일은 제외된 모듈을 참조하며 그대로 실행되지 않습니다.
- 이 소스는 운영 코드의 **발췌본**입니다. 그대로 빌드해 실행 가능하다고 보증하지 않습니다(데이터 파일·운영 스크립트·REST 서버 일부 제외).

## 알아 두세요 (한계 고지)

- 법률·행정 자문이 아닙니다. 인용 전에 **원문을 반드시 확인**하세요.
- 기본은 **현행판만** 검색합니다. 현행이 아닌 근거에는 판본 상태(`edition_state`, `edition_warning`)가 붙습니다. 단체협약의 현행 판정은 폴더 연도 근사(`edition_basis=folder_year_approx`)이므로 단정하지 마세요.
- **기준일(`as_of`)은 법령·기관 내규에 적용됩니다**(시행 구간 기준). 단체협약·경영공시는 `as_of` 를 주어도 현행만 보여 주고 `as_of_note` 안내를 붙입니다.
- 기관 내규의 현행 판정은 부칙의 시행일과 다른 규정 부칙에 의한 폐지를 반영하지만 규칙 기반이라 빠진 경우가 있을 수 있습니다. 인용 전에 부칙을 확인하세요.
- 법령 정본·연혁 판의 시점 본문 불일치는 12-20 에 전수 대조·교정했습니다(파일이 없는 과거 판 등 일부는 남음). 경영공시 수정공시는 원본과 정정본이 함께 검색될 수 있습니다(다음 판에서 접기). 상세는 [docs/12](docs/12_tables_indexes_platform.md#9-알려진-한계2026-12-19-감사).
- «최신»·«최근» 같은 말은 의미 검색이 날짜로 구분하지 못합니다. 경영공시는 `period="latest"` 나 `sort="latest"` 를 함께 쓰세요.
- 임원 정보는 공시 시점 기준입니다. 임기 종료일이 지난 임원에는 `term_expired` 가 붙지만, 후임 임명 전까지 직무를 수행할 수 있으니 «공석» 으로 단정하지 마세요.
- 개인정보는 응답 단계에서 **일부만** 마스킹합니다(주민번호형·휴대폰·개인 메일). 이름·주소·계좌번호·일반전화는 탐지하지 못합니다. 공고문 속 실명이 남아 있을 수 있어 재게시는 삼가세요.
- `structured_query`·`find_cases`·`query_sql` 은 **적재된 표본·추출 결과** 기준입니다. 순위·최다·전 기관 합계를 단정하지 마세요. 0건은 «없음»이 아니라 «확인되지 않음»일 수 있습니다.
- 사례 카드는 LLM 추출 **표본**이며 전수가 아닙니다(문서 풀 일부, 재현율 100% 아님). 자세한 수치는 [docs/08](docs/08_structured_cases_sql.md), [docs/09](docs/09_evaluation.md)에 있습니다.
- 수집·변환 과정에서 일부 표나 서식이 달라 보일 수 있고, 신규 공시 반영은 하루 정도 늦을 수 있습니다.
- 키별 호출 한도가 있으며 초과하면 429 응답이 옵니다. 서비스 개선·오남용 방지를 위해 접속·질의 기록(마스킹된 질의 등)을 남길 수 있습니다([docs/10](docs/10_operations.md)).

## 데이터 출처와 이용 조건

- 경영공시·기관 내규·단체협약: [ALIO 공공기관 경영정보 공개시스템](https://www.alio.go.kr)의 공개 자료
- 법령: [국가법령정보센터](https://www.law.go.kr)(법제처) 공개 API
- 각 출처의 **이용 조건 확인이 필요한 사항**은 [NOTICE.md](NOTICE.md)에 정리했습니다. 이 저장소는 출처 데이터를 재배포하지 않습니다.

## 라이선스

이 저장소의 문서와 소스는 [MIT 라이선스](LICENSE)로 공개합니다. 서비스가 사용하는 **출처 데이터(ALIO·법제처 등)와 사용한 모델·소프트웨어는 각자의 이용 조건을 따릅니다**([NOTICE.md](NOTICE.md)).

## 문의

GitHub 이슈로 남겨 주세요(`bigone-kcrew/alio-rag`). 접속 키 신청은 서비스 안내 페이지에서 합니다.

## 사용한 오픈소스·모델

| 구분 | 이름 | 저장소 |
|---|---|---|
| 문서 변환 | kordoc | https://github.com/chrisryugj/kordoc |
| 문서 변환(구형 doc·ppt) | MarkItDown | https://github.com/microsoft/markitdown |
| 수집(크롤러 엔진) | Crawl4AI | https://github.com/unclecode/crawl4ai |
| 데이터베이스 | PostgreSQL | https://github.com/postgres/postgres |
| 벡터 색인 | pgvector | https://github.com/pgvector/pgvector |
| 한글 키워드 색인 | pg_bigm | https://github.com/pgbigm/pg_bigm |
| 임베딩 실행 | Ollama | https://github.com/ollama/ollama |
| 임베딩 모델 | bge-m3 | https://huggingface.co/BAAI/bge-m3 |
| 재랭크 모델(기관 내규·법령 검색) | KURE-Reranker-nano | https://huggingface.co/nlpai-lab/KURE-Reranker-nano |
| 사례 카드 추출 LLM | EXAONE | https://github.com/LG-AI-EXAONE |

각 프로젝트의 라이선스와 이용 조건을 따릅니다([NOTICE.md](NOTICE.md)).
