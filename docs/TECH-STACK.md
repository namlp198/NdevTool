# Tech stack

## Languages

- TypeScript: main, preload, renderer.
- PowerShell, shell: script triển khai.

## Frameworks and libraries

- Electron 33, React 18, Vite 6, Tailwind 3, lucide-react (`package.json`).

## Toolchain and versions

- TypeScript 5.7; Node.js 22 trong CI.
- Đóng gói: `scripts/deploy-package.cjs` (zip) và `scripts/build-installer.cjs` (bộ cài Windows).
- Kiểm tra kiểu: `npx tsc --noEmit`. Repo chưa có test tự động.
