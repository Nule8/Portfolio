# 눌이 · 영상편집 포트폴리오

강유빈(눌이 · Nule)의 편집 포트폴리오 사이트입니다. 프로필·기본 스펙·연락처와 유튜브 작업물 25편을 담았습니다.

- 프로필 (강유빈 / 눌이 · Nule) + 연락처 칩 (이메일 · TEL · 디스코드, 각각 복사 버튼)
- `01 기본 사항` — 스킬/툴 (Premiere Pro · After Effects), 지역, JLPT
- `02 대표 작업물` — 대형 카드 3칸 (컨텐츠 · LookSam / 저챗 · 니니아 / 게임 · 쌍튜브)
- `03 이외 작업물` — `저챗` 7편 / `게임` 8편 / `컨텐츠` 7편, 총 22편 (대표 3편 제외) 가로 드래그 목록(마우스 드래그 · 터치 스와이프 · 좌우 화살표)
- `04 연락처` — 이메일 `tivmfks13@naver.com`, TEL `010-6509-4628`, 디스코드 `Nuleyo`

## 구조

```
index.html   페이지 전체 (스타일·스크립트 포함)
fonts.css    표시용 서체 선언
fonts/       Paperlogy 5Medium / 7Bold
thumbs/      프로필 이미지(avatar.jpg) + 유튜브 썸네일 25장 (800×450 JPEG)
.nojekyll    GitHub Pages 정적 배포용
```

## 작업물 갱신

- 대표 작업물: `.feat-grid` 안의 `<a class="feat">` 카드. 썸네일은 `thumbs/{영상ID}.jpg`.
- 이외 작업물: 각 `.rail` 안의 `<a class="vcard">` 카드. 카테고리 제목 옆 `<span class="cnt">` 편수도 함께 고칩니다.
- 카드 이미지는 `onerror="thumbErr(this)"` 로 로컬 썸네일 → `i.ytimg.com` → 그라데이션 카드 순서로 떨어집니다.
