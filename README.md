# My Page

Astro 기반 개인 홈페이지 프로젝트입니다.

최종 배포 목표는 GitHub Pages의 `github.io` 주소입니다.

## Project Structure

현재는 Home 페이지만 구성하고, 이후 About, Projects, Posts 페이지를 추가할 수 있도록 시작합니다.

```text
/
├── AGENTS.md
├── public/
├── src/
│   ├── components/
│   ├── layouts/
│   └── pages/
│       └── index.astro
└── package.json
```

## Commands

All commands are run from the root of the project.

| Command | Action |
| :-- | :-- |
| `npm install` | Install dependencies |
| `npm run dev` | Start local dev server |
| `npm run build` | Build production files to `dist/` |
| `npm run preview` | Preview the production build |
