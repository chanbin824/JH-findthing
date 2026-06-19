# 장흥고 분실물 안내

장흥고등학교 학생회가 교내 습득물을 사진과 함께 안내하기 위한 정적 웹사이트입니다. 별도의 빌드 과정이나 서버 없이 Cloudflare Pages에 그대로 배포할 수 있습니다.

> 현재 분실물 4건은 레이아웃 확인용 **예시 자료**입니다. 실제 배포 전 반드시 삭제하거나 실제 자료로 교체하세요.

## 구조

```text
.
├─ index.html                 # 분실물 목록, 검색, 필터, 상세 보기
├─ guide.html                 # 이용 및 수령 안내, FAQ
├─ about.html                 # 사이트 목적, 기능, 콘텐츠 정책
├─ privacy.html               # 개인정보처리방침
├─ 404.html                   # 오류 페이지
├─ _headers                   # Cloudflare 보안·캐시 헤더
├─ assets/
│  ├─ css/styles.css          # 전체 디자인
│  ├─ js/common.js            # 공통 메뉴, 연도, canonical URL
│  ├─ js/app.js               # 검색·필터·상세 보기 기능
│  ├─ js/lost-items.js        # 분실물 데이터: 주로 수정할 파일
│  └─ images/items/           # 분실물 사진
└─ sitemap.example.xml        # 도메인 확정 후 사용할 사이트맵 원본
```

## 새 분실물 등록

1. 물건만 보이도록 사진을 찍습니다. 이름, 학번, 학생 얼굴, 전화번호, 카드 번호, 기기 알림은 가립니다.
2. 긴 변 기준 1,200~1,600px 정도의 WebP 또는 JPEG로 저장합니다. 권장 용량은 장당 300KB 이하입니다.
3. 파일명을 영문 소문자와 관리 번호로 지정해 `assets/images/items/`에 넣습니다. 예: `jh-2026-005.webp`
4. `assets/js/lost-items.js`의 배열 맨 위에 기존 항목 하나를 복사해 추가합니다.
5. 각 값을 수정하고 실제 게시물에서는 `demo: false`로 지정하거나 `demo` 줄을 삭제합니다.

```js
{
  id: "JH-2026-005",                 // 중복되지 않는 관리 번호
  title: "회색 후드 집업",
  category: "의류·잡화",             // 전자기기/의류·잡화/학용품/생활용품/기타
  foundDate: "2026-06-20",           // YYYY-MM-DD
  registeredDate: "2026-06-20",
  foundLocation: "본관 3층 복도",
  storageLocation: "학생회실",
  status: "보관중",                   // 보관중/반환완료
  image: "assets/images/items/jh-2026-005.webp",
  imageAlt: "회색 후드 집업의 앞면 사진", // 사진을 보지 못해도 이해 가능한 설명
  features: "회색, 지퍼형, 앞주머니 두 개",
  note: "옷 안쪽 표시는 본인 확인을 위해 공개하지 않습니다.",
  demo: false
}
```

쉼표 누락이 가장 흔한 오류입니다. 항목과 항목 사이에는 반드시 쉼표가 있어야 합니다. 날짜는 최신 등록 자료가 먼저 보이도록 `registeredDate`를 기준으로 자동 정렬됩니다.

### 반환 처리

해당 항목의 `status`를 `"보관중"`에서 `"반환완료"`로 변경하고 다시 배포합니다. 운영 기준에 따른 공개 기간이 지나면 데이터 항목과 사진 파일을 함께 삭제합니다.

## 로고 교체

현재 `assets/images/school-mark.svg`는 공식 교표를 임의로 복제하지 않고 이 사이트용으로 제작한 책·새싹 심벌입니다. 학교가 사용을 허가한 공식 로고 파일이 있다면 같은 파일명으로 교체하면 모든 페이지에 자동 반영됩니다. 권장 형식은 배경이 투명한 정사각형 SVG 또는 PNG입니다.

## Cloudflare Pages 배포

Git 저장소에 파일을 올린 뒤 Cloudflare Dashboard에서 Workers & Pages → Create → Pages → Git 연결을 선택합니다.

- Framework preset: `None`
- Build command: 비워 둠
- Build output directory: `/` 또는 저장소 루트에 해당하는 값

직접 업로드를 사용할 경우 프로젝트 폴더 전체를 Pages 업로드 화면에 넣으면 됩니다. `_headers`도 함께 배포되어야 합니다.

## SEO 배포 전 체크

도메인은 코드 작성 시점에 알 수 없으므로 아래 작업은 실제 주소가 정해진 뒤 한 번만 진행합니다.

1. `sitemap.example.xml`의 `https://YOUR-DOMAIN`을 실제 도메인으로 바꿉니다.
2. 파일명을 `sitemap.xml`로 변경합니다.
3. `robots.txt` 마지막 줄에 `Sitemap: https://실제도메인/sitemap.xml`을 추가합니다.
4. Google Search Console과 네이버 서치어드바이저에 도메인을 등록하고 사이트맵을 제출합니다.
5. `assets/images/og-cover.svg`는 배포 전 1200×630 PNG로 변환하면 카카오톡 등 더 많은 공유 서비스에서 안정적으로 미리보기가 표시됩니다. 변환 후 각 HTML의 `og:image` 확장자도 변경합니다.

페이지별 제목·설명, 시맨틱 HTML, FAQ 구조화 데이터, 동적 canonical URL, 모바일 레이아웃, 이미지 대체 텍스트는 이미 적용되어 있습니다.

## AdSense 신청 전 체크

- 예시 자료를 삭제하고 실제 분실물과 자체 작성 콘텐츠를 충분히 운영합니다.
- 개인정보처리방침의 시행일, 운영 주체와 문의 경로가 실제 상황과 일치하는지 검토합니다.
- AdSense 승인 후 발급받은 게시자 ID로 광고 스크립트와 `ads.txt`를 추가합니다. 승인 전 임의의 ID를 넣지 마세요.
- 광고가 메뉴, 상세 보기 버튼, 수령 안내와 혼동되지 않도록 별도 광고 영역을 사용합니다.
- 학교명·공식 로고·광고 수익 처리에 관한 학교 내부 승인을 먼저 확인합니다.

광고 서비스가 실제로 도입되는 시점에는 개인정보처리방침의 쿠키·광고 항목을 실제 설정에 맞게 다시 검토해야 합니다.

## 로컬 확인

파일을 직접 열어도 대부분 동작하지만, 실제 배포 환경과 동일하게 확인하려면 이 폴더에서 간단한 정적 서버를 실행합니다.

```powershell
python -m http.server 8080
```

브라우저에서 `http://localhost:8080`을 열고 모바일/PC 화면, 검색, 필터, 상세 창과 모든 링크를 확인합니다.
