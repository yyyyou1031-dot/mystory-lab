# 《밤의 세탁소: 거짓된 10시》 — 1인용 웹 방탈출 (v2 · 탐색형)

무료 샘플. 단일 HTML, 설치·계정 없음, 외부 라이브러리·폰트·네트워크 요청 없음.

- 라이브: https://yyyyou1031-dot.github.io/mystory-lab/solo-escape/
- 플레이: 15~25분 · PC/모바일 · 진행 자동 저장(localStorage)

## v2에서 바뀐 것

| 항목 | v1 | v2 |
|---|---|---|
| 화면 | SVG 도면 + 번호 나열 칩 13개 | **실사 전경 2컷(매장·작업실) 위 직접 클릭 핫스팟 15곳** |
| 안내 | "이것은 ~라는 뜻" 해설, 단계 목록 | 해설 없음. 사물 이름 + 사실 1~2줄만 |
| 추리 | 7단계 선형 4지선다 | **자유 탐색 → '사건 결론' 4문항 일괄 제출** |
| 피드백 | 단계별 정답 공개 | "4개 중 n개 정확" (어느 항목인지 비공개), 오답 후 새 단서 필요 |
| 사운드 | 루프 물방울 앰비언트 | **루프 배경음 0** · 상호작용 효과음만 |
| 발견 보조 | 없음(번호 칩) | 호버 윤곽 · 돋보기(2.6초) · 탭 영역 확대 · 헛클릭 무벌점 |

## 구조

```
solo-escape/
├─ index.html                게임 본체(단일 파일)
├─ assets/                   실사 22컷 (전경 2 · 클로즈업 20)
├─ tests/test_e2e.py         Playwright E2E (데스크톱+모바일 완주)
├─ redesign_consensus.md     ★ 4자 합의·구현 기록(스포일러 포함)
├─ redesign_round1_summary.md  3사 독립안 정리
├─ redesign_consensus_v2.md / _v3.md   2·3라운드 비판·반영표
├─ blind_test_v2_packet.md   정답 없는 블라인드 테스트 패킷
├─ consult_brief_v3.md       1라운드 의뢰서
└─ consensus.md / consult_brief*.md / blind_test*.md   (v1 기록, 참고용)
```

## 검증

```
cd solo-escape && python3 tests/test_e2e.py
```

- 데스크톱 1366×900 · 모바일 390×844 완주, **PASS 178 / FAIL 0**
- 콘솔 에러 0 · 실패 요청 0 · 외부 요청 0 · 가로 넘침 0
- 좌표 클릭으로 15곳 조사 → 자물쇠 1218 → CCTV → 사물함 → 결론 오답/부분 피드백/재제출 잠금 → 정답 → 도어락 → 엔딩

## 배포

`mystory-lab/solo-escape/`(원본) → `mystory-lab/dist/solo-escape/` → `gh-pages-src/solo-escape/` 3곳 동기화 후 GitHub Pages.

※ 스포일러(진범·정답 코드)는 `redesign_consensus.md`에만 있습니다.
