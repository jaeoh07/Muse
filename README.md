# 뮤즈 아바타 자랑

Muse 아바타를 자랑하고 하트를 받는 갤러리 & 전체 랭킹 사이트.
팬이 만든 비공식 사이트이며 Meta와 관련이 없습니다.

## 기능

- 아바타 올리기 (이미지, 이름, 닉네임, 카테고리, 소개, 공유 링크)
- 전체 랭킹 (하트 순) / 최신순 정렬, 카테고리 필터, 검색
- 하트: 계정당 게시물 하나에 한 번만 (DB unique 제약으로 강제)
- 상세 보기 + 아바타 공유 링크 복사

## 구조

- 프론트엔드: `index.html` 단일 파일 (GitHub Pages 호스팅, 무료)
- 백엔드: Supabase 무료 티어 (Postgres + Auth + Storage)
- 로그인: 익명 계정 (가입 없이 바로 사용, 기기당 계정 1개)

## 세팅

1. **Supabase 프로젝트 생성** — supabase.com에서 무료 프로젝트 생성
2. **스키마 적용** — 대시보드 SQL Editor에서 `supabase/schema.sql` 전체 실행
3. **익명 로그인 켜기** — Authentication → Providers → Anonymous sign-ins 활성화
4. **키 입력** — Project Settings → API에서 Project URL과 anon public key를 복사해
   `index.html` 상단 `SUPABASE_URL`, `SUPABASE_ANON_KEY`에 입력
   (anon key는 공개용 키라 코드에 넣어도 됩니다. service_role 키는 절대 넣지 마세요.)
5. **GitHub Pages 켜기** — 레포 Settings → Pages → Source: Deploy from a branch,
   Branch: `main` / `(root)` 선택 후 Save

키를 입력하기 전에는 데모 모드(이 브라우저에만 저장)로 동작합니다.
