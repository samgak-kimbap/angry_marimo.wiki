 `Next.js`와 `React 19`를 기반으로 한 풀스택 프로젝트로, `Prisma` 데이터베이스 ORM을 사용하고 있습니다. 결제 시스템은 `Toss Payments`를 통해 처리하며, 상태 관리는 `Zustand`로 구현했습니다. 인증은 `JWT(JSON Web Token)` 방식으로 관리하고 있으며, `Vitest`와 `Playwright`를 활용한 테스트 환경을 구축하여 코드 안정성을 높였습니다. 또한, `ESLint`와 `Prettier`를 적용해 코드 스타일을 유지하고, `TypeScript`를 적극 활용하여 타입 안정성과 개발 생산성을 향상시켰습니다.

## 🏗️ 프레임워크 & 라이브러리
- **Next.js** (`next`): React 기반 풀스택 프레임워크  
- **React 19** (`react`, `react-dom`): 최신 React 버전  
- **Zustand** (`zustand`, `auto-zustand-selectors-hook`): 상태 관리  

## 🛢️ 데이터베이스 & Prisma
- **Prisma** (`@prisma/client`, `prisma`): ORM (Object-Relational Mapping)  
- **Prisma 명령어**
  - `db:migrate`: 마이그레이션 적용 후 Prisma 클라이언트 코드 생성  
  - `db:push`: 스키마 변경 사항을 DB에 반영  
  - `db:pull`: 기존 DB 구조를 Prisma 스키마로 가져옴  
  - `db:generate`: Prisma 클라이언트 코드 생성  

## 💳 결제 시스템
- **Toss Payments SDK** (`@tosspayments/tosspayments-sdk`): 결제 처리  

## 🔒 보안 & 인증
- **JWT (JSON Web Token)** (`jsonwebtoken`, `@types/jsonwebtoken`): 인증 및 토큰 기반 보안  

## ✅ 테스트 & QA
- **Vitest** (`vitest`): Vite 기반 테스트 프레임워크  
- **Playwright** (`@playwright/test`): E2E(End-to-End) 테스트 자동화 도구  
- **React Testing Library** (`@testing-library/react`): React 컴포넌트 테스트  

## 🛠️ 코드 품질 & 린팅
- **ESLint** (`eslint`, `eslint-config-next`, `eslint-config-prettier` 등)  
- **Prettier** (`prettier`): 코드 스타일 포매터  
- **TSLint 관련 패키지** (`@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`)  
- **보안 검사** (`eslint-plugin-security`)  
- **React 성능 최적화 린트** (`eslint-plugin-react-perf`)  
- **정렬 관련 린트** (`eslint-plugin-perfectionist`)  

## ⚙️ 빌드 & 환경 설정
- **TypeScript** (`typescript`, `@types/react`, `@types/node` 등)  
- **Babel** (`@babel/core`, `@babel/preset-env`): JS 트랜스파일링  
- **TS Node** (`ts-node`): TypeScript 실행 환경  
- **환경 변수 관리** (`dotenv`)  

## 🔗 기타
- **Vite 플러그인** (`vite-tsconfig-paths`): TSConfig 기반 경로 해석  
- **ESLint의 TypeScript 해석 지원** (`eslint-import-resolver-typescript`)  

---