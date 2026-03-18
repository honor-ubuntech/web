# My Business Website

Next.js와 Tailwind CSS를 사용한 현대적인 비즈니스 웹사이트입니다.

## 기능

- 🎨 반응형 디자인
- ⚡ Next.js 13+ App Router
- 🎯 Tailwind CSS 스타일링
- 📱 모바일 최적화
- ♿ 접근성 지원

## 시작하기

### 필요한 것
- Node.js 18.17 이상
- npm 또는 yarn

### 설치

```bash
npm install
```

### 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인하세요.

### 빌드

```bash
npm run build
npm run start
```

## 프로젝트 구조

```
├── app/
│   ├── page.tsx           # 홈 페이지
│   ├── layout.tsx         # 레이아웃 (헤더, 푸터)
│   └── globals.css        # 글로벌 스타일
├── components/            # 재사용 가능한 컴포넌트
├── public/               # 정적 파일
└── package.json
```

## 커스터마이징

### 색상 변경
`tailwind.config.ts`에서 테마 색상을 수정하세요.

### 콘텐츠 수정
`app/page.tsx`의 텍스트와 섹션을 수정하세요.

### 컴포넌트 추가
`components/` 디렉토리에 새로운 컴포넌트를 생성하세요.

## 배포

### Vercel에 배포 (권장)

```bash
npm install -g vercel
vercel
```

### 다른 호스팅 서비스
Next.js는 모든 Node.js 호스팅에서 실행 가능합니다.

## 라이선스

MIT
