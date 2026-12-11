# youngeunkim.kr — 김영은 첼리스트 공식 홈페이지

첼리스트 김영은(수원대학교 음악대학 교수)의 공식 홈페이지 시안입니다.
빌드 도구 없이 **`index.html` 한 파일**과 `assets/` 이미지만으로 동작하는 정적 사이트이며,
GitHub Pages에 그대로 올려 쓰도록 만들었습니다.

```
youngeunkim-kr/
├── index.html        모든 내용·스타일·스크립트 (이 파일만 고치면 됩니다)
├── assets/img/       웹 최적화 이미지
├── CNAME             youngeunkim.kr
├── favicon.svg
├── robots.txt
└── sitemap.xml
```

## GitHub Pages로 올리기

1. 새 저장소(예: `youngeunkim-kr`)를 만들고 이 폴더의 파일을 **루트에 그대로** 올립니다.
2. Settings → Pages → Source를 `Deploy from a branch` / `main` / `/ (root)`로 지정합니다.
3. Custom domain에 `youngeunkim.kr`을 입력하고 `Enforce HTTPS`를 켭니다.
   (`CNAME` 파일에 이미 도메인이 적혀 있습니다.)
4. 가비아 DNS에서 기존 ChatGPT 사이트 연결 레코드를 GitHub Pages 안내 값으로 바꿉니다.
   - `A` 레코드: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME`(www): `계정명.github.io`
   - 기존 레코드는 삭제하지 말고 백업해 두었다가, 새 사이트가 열리는 것을 확인한 뒤 정리합니다.

## 자주 고치는 곳

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 히어로 문구·소개 | `<!-- ============ HERO ============ -->` 안의 `h1`, `.hero-lead` |
| 공연 소식·포스터 (12/14) | `<!-- ============ NEWS · 2026.12.14 ============ -->` 의 `.news-facts`, `.news-block`, `.news-note` / `assets/img/concert-20261214-poster.jpg` |
| 연주 영상 카드 | `<!-- ============ 01 VIDEOS ============ -->` 의 `.vcard` 묶음 |
| 독주회 정보·감사 인사 | `<!-- 02 RECITAL -->` 의 `.recital-facts`, `.recital-note` |
| 프로그램·해설 | `<!-- 02 RECITAL -->` 의 `<details class="work">` 6개 (첫 곡만 `open`) |
| 교육 활동 | `<!-- 03 TEACHING -->` 의 `.path`, `.pillar` |
| 지난 공연 | `<!-- 04 ARCHIVE -->` 의 `.arch` 카드 |
| 약력·앙상블 | `<!-- 05 BIOGRAPHY -->` 의 `.bio-main`, `.cv`, `.ensemble` |
| 문의·이메일 | `<!-- 06 CONTACT -->` 의 `.mail-link`, `data-mail` 값(복사 버튼과 함께 수정) |

### 영상 카드를 추가할 때

```html
<figure class="vcard reveal" data-video="유튜브영상ID" data-title="영상 제목">
  <button class="stage" type="button" aria-label="…영상 재생">
    <img src="assets/img/yt-새이름.jpg" width="720" height="1280" alt="…" loading="lazy">
    <span class="play" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M8 5.5v13l11-6.5z"/></svg></span>
    <span class="dur">Shorts</span>
  </button>
  <figcaption>
    <span class="idx">07</span>
    <h3>곡명</h3>
    <span class="composer">작곡가 · 무대 실황</span>
  </figcaption>
</figure>
```

- 세로(Short) 썸네일은 `https://i.ytimg.com/vi/{영상ID}/oar2.jpg`(1080×1920)를 받아
  가로 720px·JPEG 품질 80 정도로 줄여 `assets/img/`에 넣습니다.
- 클릭하면 `youtube-nocookie.com` 임베드로 그 자리에서 재생됩니다(자동 재생).

### 이미지 규격

| 파일 | 용도 | 권장 크기 |
|---|---|---|
| `portrait.jpg` | 히어로 세로 사진 | 960×1280 (3:4) |
| `portrait-cello-square.jpg` | 약력 소개 사진(첼로를 안은 스튜디오 컷, apple-touch-icon 겸용) | 800×800 |
| `portrait-square.jpg` | 옛 네이비 재킷 증명사진 (미사용 보관) | 600×600 |
| `poster.jpg` | 2026 독주회 포스터 | 폭 1000 |
| `concert-20261214-poster.jpg` | 12/14 〈정조와 공자의 만남〉 포스터 | 폭 1200 (2:3) |
| `program.jpg` / `notes.jpg` / `artists.jpg` | 프로그램지·해설·연주자 소개 | 폭 900 |
| `winter-2025.jpg` / `spring-2025.jpg` | 지난 공연 포스터 | 폭 900 |
| `posters/*.jpg` | 2006~2023 지난 공연 포스터 28건 (파일명 `날짜-공연명.jpg`) | 폭 1000 |
| `rehearsal.jpg` | 교육 활동 사진 | 폭 1400 |
| `yt-*.jpg` | 영상 썸네일 | 720×1280 |

## 표기 원칙 (고칠 때 지켜 주세요)

- 본문·헤더에서는 **'수원대학교 음악대학 교수'**까지만 씁니다. '음악테크놀로지대학장'은
  **약력(프로필) 안에서만** 표기하고, '화성시문화관광재단 이사'는 쓰지 않습니다.
- 공연 문구에 **가격·예매·티켓** 표현을 넣지 않습니다.
  2026 독주회는 이미 끝난 공연이므로 **'2026. 11. 28 (토) 예술의전당 인춘아트홀 · 성료'**
  기록과 감사 인사로만 남깁니다.
- 관람 안내는 주최 측 안내를 그대로 옮깁니다. 12/14 〈정조와 공자의 만남〉은
  **'지역주민 초청 · 선착순 자유 입장'**으로 적습니다.
- 영상·SNS 링크는 유튜브 `@김영은cello`, 인스타그램 `@kimyoungeun2799`로 연결합니다.

## 미리보기

`index.html`을 브라우저로 열면 그대로 보입니다(서버 필요 없음).
`sibling` 폴더 `work/youngeunkim-kr-preview/`에 데스크톱·태블릿·모바일 화면 캡처를 두었습니다.
(이 폴더는 사이트에 함께 올리지 않습니다.)
