문화 지킴이 버전 2 — Vercel 배포용

버전 3이 아닌 버전 2의 소스를 복원해 Vercel용으로 구성했습니다.

폴더 구조
vercel.json
.vercelignore
README_KO.txt
public/
  index.html
  app.js
  data.js
  style.css
  portability.js
  culture-keepers-web.zip

GitHub를 통한 Vercel 배포
1. 이 ZIP의 압축을 모두 풉니다.
2. GitHub 저장소에 ZIP 파일 자체가 아닌 압축을 푼 내용을 올립니다.
   저장소 첫 화면에서 vercel.json과 public 폴더가 함께 보여야 합니다.
3. Vercel의 Add New > Project에서 해당 GitHub 저장소를 Import합니다.
4. 아래 설정을 확인하고 Deploy합니다.
   Framework Preset: Other
   Root Directory: ./ (vercel.json이 있는 위치)
   Build Command: Override를 켜고 입력란을 비웁니다.
   Install Command: Override를 켜고 입력란을 비웁니다.
   Output Directory: public
   환경변수: 필요 없음

기존 프로젝트가 있다면
기존 소스를 이 파일 내용으로 교체하고, Settings > Build and Deployment에서
Next.js/Vite 등 이전 프레임워크 설정과 npm run build를 위 설정으로 바꿉니다.
Root Directory를 public 또는 dist로 지정하지 마세요. vercel.json이 있는 위치를 사용합니다.
새 배포를 실행하세요. 로컬 .vercel 폴더와 기존 배포용 설정은 이 패키지에 포함하지 않았습니다.

명령줄을 사용하는 경우 (Node.js 설치 후)
vercel.json이 있는 폴더에서 실행: npx vercel --prod
Vercel 로그인 및 프로젝트 선택은 자신의 계정으로 진행합니다.

로컬에서 먼저 보기
public/index.html을 브라우저로 열면 됩니다.
퀴즈·게임은 인터넷 없이도 실행됩니다. 웹 글꼴과 외부 참고 자료에는 인터넷이 필요합니다.

수정 사항
- public 폴더를 명시한 정적 사이트 구성 및 Vercel 설정 추가.
- 서버/Python/Streamlit/Next.js 빌드가 필요 없는 HTML/CSS/JS 형식.
- 주소 복사 및 바로가기 다운로드가 실제 배포된 Vercel/커스텀 도메인 주소를 사용.
- 웹 전체 다운로드 버튼의 ZIP도 버전 2 실행 파일로 포함.
- 문화 자료·퀴즈·투호·윷놀이·줄다리기·레벨·RP 기능 유지.

주의할 점
새 Vercel 주소의 학습 기록은 기존 ChatGPT 사이트와 별개입니다.
기존 사이트에서 기록 내보내기를 한 뒤 새 사이트에서 가져오면 이어갈 수 있습니다.
오류 문구를 제공받지 않아 기존 배포 실패의 정확한 원인은 단정하지 않았습니다.
소스 구문·폴더·압축·로컬 동작을 확인했으며, 사용자의 Vercel 계정에 실제 배포한 것은 아닙니다.

공식 문서
https://vercel.com/docs/builds/configure-a-build
https://vercel.com/docs/git
https://vercel.com/docs/projects/deploy-from-cli
