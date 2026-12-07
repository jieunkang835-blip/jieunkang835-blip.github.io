# Jieun Kang — Personal Academic Website

정적 HTML/CSS 한 페이지짜리 웹사이트입니다. 빌드 과정이 없어서 파일을 그대로 GitHub Pages에 올리면 됩니다.

## 폴더 구조

```
index.html                          ← 페이지 내용 전부 (프로필, Updates, Publications)
favicon.ico                         ← 탭 아이콘 (Safari·구형 브라우저용)
assets/css/style.css                ← 디자인 (색상은 맨 위 :root 변수에서 변경)
assets/images/profile.jpg           ← 프로필 사진
assets/images/favicon.svg           ← 탭 아이콘 (최신 브라우저용)
assets/images/apple-touch-icon.png  ← 아이폰 홈 화면 아이콘 (180×180)
assets/images/pub-*.svg             ← 논문 썸네일 5개
```

아이콘을 바꿀 때는 아이콘 파일 3개(`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`)를 함께 바꿔야 모든 브라우저에서 똑같이 보입니다.

## 로컬에서 미리 보기

`index.html`을 더블클릭하면 브라우저에서 열립니다.

## 배포 (GitHub Pages)

사이트 파일은 https://github.com/jieunkang835-blip/website 저장소의 `main` 브랜치에 있습니다.

1. **jieunkang835-blip 계정으로** 로그인해 저장소의 **Settings → Pages**에 들어갑니다.
   (Pages 설정은 저장소 소유자/관리자만 바꿀 수 있습니다.)
2. Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 지정하고 **Save**를 누릅니다.
3. 1–2분 뒤 **https://jieunkang835-blip.github.io/website/** 에서 사이트가 보입니다.

주소 끝의 `/website` 없이 `https://jieunkang835-blip.github.io`로 쓰고 싶다면,
**Settings → General**에서 저장소 이름을 `jieunkang835-blip.github.io`로 바꾸면 됩니다(페이지는 그대로 동작합니다).

### 수정 사항 올리기

- 간단한 수정은 GitHub 웹에서 파일을 열고 연필(✏️) 아이콘으로 바로 고친 뒤 **Commit changes**를 누르면 됩니다.
- 터미널에서는 이 폴더에서 `git add -A && git commit -m "Update site" && git push` 를 실행합니다.
  (처음 한 번은 `gh auth setup-git`을 실행해 두어야 비밀번호 없이 push 됩니다.)
- 숨김 폴더 `.claude/`는 작업 중에 생긴 파일이라 `.gitignore`로 업로드에서 제외되어 있습니다.

## 자주 하는 수정

- **새 소식 추가**: `index.html`의 `<ul class="updates">` 안에서 `<li>…</li>` 한 줄을 복사해 맨 위에 붙이고 날짜와 내용을 바꿉니다.
- **새 논문 추가**: `<section id="publications">` 안의 `<article class="paper">…</article>` 블록 하나를 복사해 맨 위에 붙이고,
  DOI 링크(3곳), 썸네일 경로, 제목, 저자(본인 이름은 `<b>Jieun Kang</b>`), 저널, 연도를 바꿉니다.
- **썸네일 교체**: `assets/images/`에 그림 파일(PNG/JPG/SVG)을 넣고 해당 `<img src="…">` 경로를 바꿉니다.
  논문의 실제 그림(그래픽 초록 등)을 쓰고 싶다면 각 저널의 재사용 정책을 확인하세요.
  (현재 썸네일은 이 사이트용으로 새로 그린 일러스트라 저작권 문제가 없습니다.)
- **CV 추가**: PDF를 `assets/files/cv.pdf`로 넣고, `index.html`에서 `CV` 링크 줄의 주석(`<!-- … -->`)을 풀면 됩니다.
- **링크 색 바꾸기**: `assets/css/style.css` 맨 위 `--accent` 값을 바꿉니다. (예: Stanford Cardinal `#8C1515`)

## 정보 출처

- Stanford Z-Energy Lab 프로필: https://zhenglab.stanford.edu/people/jieun-kang
- Google Scholar: https://scholar.google.com/citations?user=r4VXbKIAAAAJ
- 논문 서지 정보(제목·저자·DOI·출판일): Crossref / OpenAlex
