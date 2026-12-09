# briefing-data

블로그 https://wwhalefe-log.vercel.app/briefing 이 읽는 데이터입니다. 사람이 고치지 않습니다.

- `index.json`: 출처 목록과 출처별 {날짜: 소식 수}
- `<출처>/<YYYY-MM-DD>.json`: 그날 브리핑 한 편(분야·소식·원문 링크·강조 표시)

RoutineSet 수집기가 만든 마크다운을 `RoutineSet/Briefing/publish_briefing.py` 가 규칙만으로(AI 없이) 바꿔 올립니다.
