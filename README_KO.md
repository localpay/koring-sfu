# Koring v3.3.0 Cloudflare SFU 배포

이 패키지는 GitHub 저장소에 넣어 배포하는 서버·회의 화면 코드입니다. 배포된 주소는 제공되지 않으며, 본인 계정에서 앱/Worker를 설정해야 동작합니다.

## 구성
GitHub Actions → Worker + Durable Objects (ROOMS, PLANS) + 정적 회의 UI → Cloudflare Realtime SFU.
미디어는 Cloudflare SFU로 중계됩니다. 별도 Pages나 TURN 서버, 기존 Node.js Mesh 서버 불필요. 브라우저는 별도 SFU App Secret을 알지 못합니다.
Workers는 회의 생성 코드, 참가자 토큰, 방장 승인 및 트랙 소유권을 검증합니다. 발행 2개(마이크/카메라 또는 공유 화면), 수신 최대 10개 트랙. 참가자별 SFU 연결 최대 2개. 최대 6인은 방장 포함 승인 인원입니다.

## 최초 설정
1. 개인/회사 Cloudflare 대시보드에서 Realtime SFU 앱을 생성하고 App ID 및 App Secret을 안전하게 보관합니다.
2. GitHub에 비공개 저장소를 생성하고 이 ZIP의 내용물을 저장소 루트로 압축 해제해 추가합니다(.github 폴더 포함).
3. 개발 PC에 Node.js 22 이상 설치. 터미널에서 다음 진행:
   
   ```bash
   npm install
   npm test
   npx wrangler login
   npx wrangler deploy
   npx wrangler secret put SFU_APP_ID
   npx wrangler secret put SFU_APP_SECRET
   npx wrangler secret put KORING_CREATE_CODE
   ```
   
   각 secret 명령은 값을 별도 입력하도록 요청합니다. 생성 코드는 운영자가 길고 무작위로 설정하고 필요한 방장에게만 안전하게 전달합니다. .env, 토큰, 실제 키를 GitHub 커밋·채팅·JS·wrangler.toml에 넣지 마세요. 최초 배포는 secret 설정 전 회의 생성 차단됩니다. 실제 배포 결과 URL/Worker 이름을 확인하세요.
4. GitHub repo Settings → Secrets and variables → Actions에 CLOUDFLARE_API_TOKEN, CLOUDFLARE_ACCOUNT_ID를 등록하고 production 환경을 구성합니다. 토큰은 해당 계정 Worker/DO 배포에 필요한 최소 권한만 부여합니다. main push 또는 Actions workflow_dispatch를 실행하면 테스트 후 Worker를 배포합니다. 최초 npm install 후 생성한 package-lock.json도 커밋하고 CI를 npm ci로 전환 권장. 실제 계정 및 GitHub Actions 실행은 미검증.
5. 배포 주소 /health 확인. 예: 응답 {"version":"3.3.0","transport":"cloudflare-realtime-sfu","configured":true}. configured은 세 가지 secret 존재 여부만 검사하며 실제 인증/통화 성공 보장은 아님.
6. Koring 회의 설정에 해당 HTTPS 주소 입력. 회의 생성 시 생성 코드, 참가자는 초대 URL과 방장 승인 사용. Worker가 동일 출처 회의 화면도 서비스하므로 별도 Pages 필요 없음.

## 운영 전 체크
- 실제 회사망과 외부망 2대, 6대 환경에서 카메라·마이크, 화면 공유, 승인·강제 퇴장, 다시 접속, 30분 유지, 가상 배경 필터, CPU/메모리/대역폭/비용 테스트.
- TURN 서버 별도 운영 안 함. 제한망에서 WebRTC 장애 가능. 사내 보안정책·네트워크 방화벽 및 Cloudflare 이용약관 검토.
- 영상/음성은 SFU를 경유하며 E2EE 보장 안 함. 전송 구간 WebRTC 암호화. 별도 녹화·미디어 저장 코드 없음.
- 공유 URL은 공개 HTTPS 및 쿼리/프래그먼트 없는 주소만 허용, 페이지 스크롤 동기화는 승인 참가자만. 각자 로그인 유지. 원격 조작은 포함하지 않음.
- 관리 코드 인증은 초기 소규모 운영용. 외부 공개 운영 전 SSO, 개설/입장 남용 방지, 계정별 요금 알림·한도 운영, 사고 대응, 개인정보 보존 및 삭제 정책 검토.
- SFU 트랙 재구독 시 연결을 재생성하므로 참가자 변동 시 잠시 끊길 수 있음. 정확한 실제 SFU 응답/네트워크 동작은 배포 후 확인 필요. 모의 API만 검증.

## 주요 공식 문서
- https://developers.cloudflare.com/realtime/sfu/
- https://developers.cloudflare.com/realtime/sfu/https-api/
- https://developers.cloudflare.com/durable-objects/
- https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/
