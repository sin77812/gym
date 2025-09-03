# GEMINI.md — PT Gym One-Page Website (Image-First, Black/Red on White)

## 0. Deliverables — Files to Produce
- /index.html                       # 원페이지 마크업 (네비게이션 없음)
- /assets/css/tokens.css            # 디자인 토큰(컬러/타입/스페이싱/쉐도우)
- /assets/css/base.css              # 리셋 + 베이스 타이포 + 접근성 기본
- /assets/css/components.css        # 카드/버튼/프라이싱/갤러리/리뷰 컴포넌트
- /assets/js/main.js                # 스크롤 애니메이션, 모달, 폼 검증
- /assets/js/lazyload.js            # 이미지 지연 로딩(IntersectionObserver)
- /assets/js/metrics.js             # GA4/스크롤 깊이/CTA 클릭 트래킹
- /assets/images/hero/hero-1.jpg    # 히어로 이미지(또는 hero.mp4 대체)
- /assets/images/trainers/*.jpg     # 트레이너 포트레이트(수평 3~5장)
- /assets/images/facility/*.jpg     # 시설 사진(기구/락커/샤워 등)
- /assets/images/cases/before-*.jpg # 전후 비교 이미지(최소 6세트)
- /assets/icons/*.svg               # 로고/소셜/아이콘(모노/라인)
- /assets/video/hero.mp4            # 6~10초 루프 영상(옵션, 소리 없음)
- /forms/submit-endpoint.md         # 폼 처리 방식(서드파티/백엔드/Email API)
- /seo/metadata.json                # title/description/OG/Twitter 카드
- /seo/sitemap.xml                  # 사이트맵
- /seo/robots.txt                   # 로봇 제어
- /legal/privacy.md                 # 개인정보처리방침(간결 버전)
- /legal/terms.md                   # 이용약관(간결 버전)
- /copy/home.md                     # 섹션별 카피 원문(국/영 선택)
- /prompts/hero_video.txt           # 히어로 이미지/영상 생성 프롬프트
- /prompts/gallery.txt              # 갤러리/전후사진 톤 통일 프롬프트
- /a11y/checklist.md                # 접근성 체크리스트(WCAG 2.2 요약)
- /perf/budget.md                   # 성능 예산(최대 전송 용량/지연 목표)
- /readme.md                        # 로컬 실행/빌드/배포 안내

## 1. Project Summary
- Goal: 이미지 중심, 스크롤 원페이지, 즉시 전환(가격/위치/트레이너/예약).
- Audience: PT를 고민 중인 20–40대 초중급.
- KPI: CTA 클릭률, 상담 신청 완료율, 스크롤 75% 도달률.

## 2. Brand & Visual Direction
- Color (tokens.css):
  - --black: #000000 / --near-black: #111111
  - --red: #E10600 / --red-dark: #B00020
  - --white: #FFFFFF / --gray-100: #F7F7F7 / --gray-700: #444444
- Usage:
  - 배경=White, 본문=Near-black, 포인트/버튼/액센트=Red
  - 사진에 검정 반투명 오버레이 40–60% + 흰 타이포 사용 가능
- Typography:
  - Display: Bold Condensed(대체: Bebas Neue 계열) — H1/Hero
  - Body: Inter/pretendard — 16–18px, 1.6 line-height
- Spacing/Radius/Shadow:
  - 8px 스케일(8,16,24,32…), radius 12–16px, soft shadow 8px

## 3. Page Structure (One-Page, No Top-Nav)
1) Hero  
   - 키카피 1줄 + 서브카피 1줄  
   - CTA: “무료 상담 신청” (#contact로 앵커 이동)  
   - 배경: hero.jpg 또는 hero.mp4(6–10초 루프, 소리 없음, 1920×1080)

2) Trainers  
   - 3–5명 카드: 사진(3:4), 전문분야 태그, 자격, 120자 소개  
   - “나에게 맞는 코치 찾기” 마이크로 CTA

3) Programs & Pricing  
   - 3티어 카드(1:1 PT / 바디체인지 / 그룹)  
   - 포함 서비스 체크아이콘, 가격 또는 “문의” 버튼  
   - 환불/연기 정책 2줄 요약

4) Facility Gallery  
   - 12장 그리드(가로 3, 모바일 2) + 라이트박스  
   - 샤워/락커/기구/스트레칭/주차/위치 가시화

5) Results & Reviews  
   - Before/After 슬라이더 6세트  
   - 실명 이니셜 + 한 줄 리뷰 + 기간/감량 수치 표기

6) Location & Hours  
   - 지도(카카오/네이버) 임베드, 영업시간, 주차/대중교통 안내

7) Contact / Booking  
   - 폼: 이름/연락처/목표/희망시간(라디오) + 동의 체크  
   - 제출 후 감사 메시지 + 카톡/인스타 버튼

8) Footer  
   - 상호/사업자/주소/연락처 + SNS 아이콘 + 저작권

## 4. Components (components.css)
- <Button>, <Card>, <PricingTier>, <TrainerCard>, <BA-Slider>, <Lightbox>, <Input>, <Checkbox>, <Toast>
- 상태: default/hover/pressed/disabled, 포커스 링 명시

## 5. Media Spec
- 이미지: JPG(품질 0.72), WebP 병행, 1600w/1200w/800w 소스셋
- 인물: 3:4 비율, 동일한 배경 톤, 조명 통일
- 전후사진: 같은 구도/거리/광원, 메타(기간/수치) 포함 캡션
- 영상: 1920×1080, 10초 이하, ≤3MB 목표(H.264, muted, loop)

## 6. Motion & Interaction
- Hero 타이포 페이드-업(0.6s), CTA 마이크로 호버
- 스크롤 진입 시 섹션 헤더 20px 상승+페이드
- 갤러리 라이트박스, 전후 슬라이더 드래그

## 7. Forms & Integrations
- 제출: Formspree/EmailJS/서버리스 중 택1 (forms/submit-endpoint.md에 기술)
- 스팸 방지: 비가시 캡차 또는 타임허니팟
- 메신저: 카카오채널/인스타 링크 버튼

## 8. SEO
- /seo/metadata.json: title, description(90–120자), OG/Twitter 이미지(1200×630, 흰 배경+검정/빨강 타이포)
- /seo/sitemap.xml, /seo/robots.txt
- H1은 Hero 1회, 섹션 H2 체계화, 이미지 대체텍스트 작성

## 9. Accessibility (a11y/checklist.md)
- 대비: 본문 4.5:1 이상, 버튼 3:1 이상
- 키보드 포커스 순서/표시, 폼 라벨/에러 aria-describedby
- 이미지 대체텍스트, 영상 대체 이미지 제공

## 10. Performance (perf/budget.md)
- LCP ≤ 2.5s(4G), CLS ≤ 0.1, JS ≤ 120KB gzip, IMG 총합 ≤ 800KB 최초뷰
- lazyload.js로 fold-below 지연 로딩, preload: hero 이미지/영상

## 11. Analytics (metrics.js)
- GA4 page_view, scroll_depth(25/50/75/100), cta_click, form_submit
- UTM 보존, 감사 페이지 이벤트

## 12. Content (copy/home.md)
- Hero: “당신의 몸을 바꾸는 단 한 곳” / 서브: “검증된 PT, 눈으로 확인하세요”
- 각 섹션 카피와 가격 표준 문안, 정책 요약 포함

## 13. Prompts (prompts/*.txt)
- hero_video.txt: 흰 배경 + 검정/빨강 소도구, 인물 손/팔 중심, 하드 라이트, 속도감 있는 컷  
- gallery.txt: 시설/기구 클로즈업, 화이트 톤, 레드 액센트 소품 일관

## 14. Legal (/legal/*.md)
- 개인정보 최소 수집/보관기간/제3자 미제공 명시
- 환불/연기/휴회 정책 간단 표기

## 15. Build & Deploy (readme.md)
- 로컬 개발, 이미지 최적화 스크립트, 배포(Vercel/Netlify) 절차
