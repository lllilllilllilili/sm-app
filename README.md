# MyOS — Personal Operating System

나를 운영하는 앱. Todo / 업무 기록 / 면접 대비 / 복습 노트 / 독서 기록을 하나의 통합 데이터 모델로 관리합니다.

## 핵심 철학

1. **모든 항목은 Item이다** — Todo, 업무 로그, 학습 카드, 복습 노트, 책 모두 하나의 추상화로 통합
2. **태그 + 링크로 횡단 연결** — "Redis" 태그가 업무 기록과 학습 카드를 자동으로 잇는다
3. **AI는 도구, 데이터는 내 것** — Claude/OpenAI는 보조. 모든 데이터는 Supabase(Postgres)에 평문 저장
4. **YAGNI** — 1인 사용 앱에 카프카, 쿠버네티스 같은 건 안 쓴다. 필요해지면 그때 추가

## 기술 스택

- **Frontend**: Next.js 14 (App Router) + TypeScript + Tailwind + shadcn/ui
- **Backend**: Supabase (Postgres + Auth + Realtime + Storage + Edge Functions)
- **AI**: Anthropic Claude API + OpenAI API (선택적)
- **배포**: Vercel
- **모바일 (추후)**: Expo + React Native (코어 로직 공유)

## 폴더 구조

```
myos/
├── AGENTS.md                    # AI 에이전트가 따라야 할 규칙 (모든 IDE 공통)
├── ARCHITECTURE.md              # 시스템 아키텍처
├── apps/
│   └── web/                     # Next.js 앱
├── packages/                    # (추후 RN 추가 시) 공유 패키지
│   ├── core/                    # 비즈니스 로직, 타입
│   ├── ui/                      # 공유 UI (가능한 것만)
│   └── api-client/              # Supabase 래퍼
├── supabase/
│   ├── migrations/              # SQL 마이그레이션
│   └── functions/               # Edge Functions (cron, AI 호출)
├── docs/
│   ├── design-docs/             # 설계 결정 기록 (ADR-style)
│   ├── exec-plans/              # 실행 계획
│   │   ├── active/              # 진행 중
│   │   ├── completed/           # 완료됨
│   │   └── tech-debt-tracker.md
│   ├── generated/               # 자동 생성 (DB 스키마 등)
│   ├── product-specs/           # 제품 사양
│   └── references/              # 외부 레퍼런스 (LLM 컨텍스트용)
├── .harness/                    # 하네스 엔지니어링 자산
│   ├── prompts/                 # 재사용 가능한 프롬프트
│   └── templates/               # 문서 템플릿
├── DESIGN.md                    # 비주얼 디자인 시스템
├── FRONTEND.md                  # 프론트엔드 컨벤션
├── PLANS.md                     # 현재 로드맵
├── PRODUCT_SENSE.md             # 제품 의사결정 원칙
├── QUALITY_SCORE.md             # 코드/제품 품질 기준
├── RELIABILITY.md               # 에러 처리, 재시도, 모니터링
└── SECURITY.md                  # 인증, RLS, 시크릿 관리
```

## 빠른 시작

```bash
# 1. 의존성 설치
cd apps/web && npm install

# 2. Supabase 로컬 시작 (선택)
supabase start

# 3. 환경 변수 설정 (.env.local)
cp .env.example .env.local

# 4. 개발 서버
npm run dev
```

## 현재 단계

**Week 1-2: MVP Phase 1** — Todo + 업무 기록  
다음: `docs/exec-plans/active/001-mvp-phase-1.md` 참고
# sm-app
