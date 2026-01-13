# Netlify 배포 방법 (이 프로젝트용)

## 1) GitHub 연동(추천)
1. 이 폴더를 GitHub repo로 올리기
2. Netlify → Add new site → Import an existing project → GitHub 선택
3. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Deploy

## 2) 수동 배포(빠름)
1. 로컬에서:
   - `npm install`
   - `npm run build`
2. Netlify → Add new site → Deploy manually
3. 생성된 `dist` 폴더를 드래그&드롭

## 환경변수 (Gemini 키 등)
Netlify 사이트 Settings → Environment variables 에서
- `GEMINI_API_KEY` 값을 추가하세요.
