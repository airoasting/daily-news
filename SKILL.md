---
name: ai-news-collage
description: 최근 1일치 AI 산업 뉴스를 탑티어 영어권 매체(Economist·NYT·Reuters·Bloomberg·WSJ·FT·WaPo·Guardian·Axios 등)에서 찾아 10건으로 추리고, 신문 스크랩 콜라주 스타일의 HTML 한 장으로 만든다. "AI 뉴스 콜라주", "오늘 AI 뉴스 10개", "/ai-news-collage" 같은 요청에 발동한다.
---

# AI 뉴스 콜라주

## 절차
1. **기간**: 오늘 기준 최근 24시간(없으면 48시간까지). 날짜를 쿼리에 넣는다.
2. **검색**: WebSearch `mode: extended`로 여러 쿼리를 한 번에 병렬 실행한다.
   - 매체명 + "AI" + 날짜 (예: "Reuters AI December 16 2026", "WSJ AI …", "Bloomberg AI …", "New York Times AI …")
   - 주제별: 칩/수출통제, 투자·IPO, 데이터센터, 규제, 고용, 저작권
   - 가장 빠른 길: 일간 AI 뉴스 모음 페이지(예: aienews.org/digest/YYYY-MM-DD/)를 web-fetch로 읽으면 NYT·FT·Bloomberg·BBC 원문 링크가 한 번에 나온다. 이걸 먼저 하고 검색은 보충용으로 쓴다.
   - 주의: allowed_domains에 nytimes·reuters·ft·economist·wsj·bbc 등을 넣으면 에러가 난다. 도메인 필터 없이 매체명을 쿼리에 넣는다.
3. **선별 기준 (10건)**: 탑티어 매체가 직접 보도했거나 인용한 것만. 한 회사가 3건 넘지 않게, 주제(돈·칩·규제·사람·문화)를 섞는다. 확인 안 된 블로그발 소문은 뺀다.
4. **글쓰기**: 각 건마다 한국어 헤드라인(20자 안팎) + 요약 2문장(숫자·고유명사 포함, "~습니다"체) + 매체명 + 링크. 원문 URL을 못 찾으면 찾은 2차 출처 링크를 쓰고 매체명은 "(via …)"로 밝힌다.
5. **HTML**: `template.html`을 복사해 `NEWS` 배열만 채운다. 1번 기사는 `size:"hero"`, 2~3건은 `"wide"`, 나머지는 기본. 저장: `output/YYYYMMDD_ai-news-collage.html`.
6. **확인**: 브라우저로 열어 스크린샷으로 겹침·잘림이 없는지 본다.
