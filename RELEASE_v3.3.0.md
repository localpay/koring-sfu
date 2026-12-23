# Koring v3.3.0 – SFU & Archive AI
2026-12-23 · 개발 배포 후보

## 변경 사항
- 기존 Koring 브랜드, 두 테마 로고, Pantone 660 C 계열 화면 및 브라우저 기능 유지.
- Mesh 서버 대신 Cloudflare Worker + Durable Objects + Realtime SFU. 참가자별 최대 발행 1개·수신 1개 PeerConnection. 승인 및 6인 제한, 입장 잠금, 채팅, 화면 공유, 협업 URL/스크롤, 예약/전용 회의실, 종료 시 알려진 트랙 강제 해지, 브라우저 비설치 게스트 참여. WebSocket 상태 알림 및 HTTP 폴링 대체 경로. 회의 개설 시 생성 코드 확인.
- PC 스크랩북의 각 항목에 AI 분석 버튼 추가. Koring AI에서 탭/스크랩북 구분, 자료 1~12개 선택, 최근 60개 전체 의미 검색/질의응답, 문서 요약(대표 문단), 근거 문단·원본 열기.
- 로컬 Ollama bge-m3 임베딩, 코사인 유사도, 메모리 캐시(모델/본문 해시), 문단 중복 구간, 선택된 문서별 최소 1개 근거 후보를 보존하는 종합 QA. 생성 모델은 별도 설치한 qwen3 또는 gemma3 등. 외부 AI 전송 없음. Ollama 로컬 전용 설정과 실행 전 사용자 동의 필요.
- Android 자료 핵심 문장 묶음 분석(기기 안, 키워드/발췌 방식) 및 SFU 웹 회의 연결 화면. 기존 수신형 URL/스크롤 동기화, 수동 URL 공유. 실제 자동 스크롤 발행, 내장 LLM, 인물 분리 배경은 미구현.

## 설치 및 데이터
- Windows x64: 압축 전체 해제 → KoringSetup.exe 또는 INSTALL_KORING.cmd. 사용자 PC에서 Microsoft WebView2 SDK/Runtime 확인 및 .NET Framework C# 컴파일. 다운로드가 필요한 인터넷 연결. 설치 경로 %LOCALAPPDATA%\Programs\Koring, 자료 경로 %LOCALAPPDATA%\Koring. 설치 시 기존 자료 폴더 삭제하지 않음. 업데이트 전 스크랩북 백업 권장. 설치 실행/컴파일은 Windows에서 확인해야 함.
- Android: APK를 기기에서 설치, 기존 v3.2.0과 앱 패키지 및 개발 서명 일치 확인. 회사 보안/Android 외부 앱 정책에 따라 설치가 제한될 수 있음. 실기기 업데이트 전 아카이브 백업 권장. 자체 생성 APK의 서명/DEX/리소스 검증 완료, ART 실기기 실행 미검증. Android Studio 소스도 별도 제공.
- 회의: Cloudflare SFU 배포 패키지 README 지침으로 운영자 배포 완료 후 HTTPS Worker 주소를 브라우저 설정에 입력. 기존 Mesh 서버는 v3.3.0 회의 경로에서 사용하지 않음. 과거 로컬 서버 프로세스는 운영자가 별도 종료. 게스트는 주소를 일반 브라우저에서 열 수 있음. 별도 TURN 서비스는 포함하지 않음. SFU DTLS-SRTP 전송 구간 암호화와 참가자 간 E2EE는 다름. SFU 서버를 경유하는 만큼 사내 보안·외부 클라우드 사용 정책 확인 필요.
- AI: Ollama는 별도 설치. 기본 127.0.0.1:11434. Ollama 클라우드 비활성화(OLLAMA_NO_CLOUD=1 또는 사용자 홈 .ollama/server.json의 disable_ollama_cloud:true) 후 재시작. 생성 모델(qwen3:1.7b 또는 qwen3:4b 등) 및 bge-m3 다운로드. 다운로드 모델 라이선스/메모리 요구량은 내부 사용 정책 확인. 문서는 PC 내 루프백 연결로만 분석.
- 텍스트 지원: 메모, 수집 웹 본문, txt/md/csv/json, Office OOXML·HWPX 등 기존 추출 지원 범위. PDF는 별도 신뢰할 수 있는 pdftotext.exe 선택 시 텍스트 PDF 최대 100쪽. OCR, 바이너리 HWP, 영상 음성 전사, 문서 전체 정밀 해석 미지원.
- AI 범위: 자료별 본문 최대 10만 자, 선택 12개 또는 최근 60개, 임베딩 최대 360개 문단, 검색/QA 최대 12개 문단, 요약 최대 16개 대표 문단. 유사도는 정답 확률 아님. 색인은 메모리 캐시이므로 재시작 후 재생성. 모바일은 발췌 중심이며 임베딩이나 생성 모델 실행하지 않음.

## 검증과 한계
- Node 서버/API/미디어 모의 테스트 8개 통과. 최대 6인 및 승인·권한, 방 밖 구독 거부, SFU 발행/구독/응답 구조, 알려진 트랙 해제, 협업 리스·매체 티켓, 모의 5개 원격 참가자 10트랙과 2개 연결 확인.
- 기존 아카이브 모델 10개 + 모의 DB/DOM·네이티브 연동 6개 통과. 모바일 발췌 알고리즘 3개 단언 통과.
- JS 구문, HTML 정적 ID, C#/Java 괄호 균형, APK v2 서명/DEX 및 ZIP 무결성 확인.
- 실 Cloudflare 계정 및 Realtime SFU 앱은 미배포. 실 미디어 트래픽, 6인 장시간 통화, 회사망 접속률, 비용, SFU 장애 복구, 모바일 장치 권한 및 Windows 컴파일/실행 미검증. Ollama 실모델 품질·속도·메모리 미검증. 사내 정식 도입 전 검증 필요.
- Cloudflare DO는 승인/토큰 기반 방 접근 제어. 공용 생성 코드는 회사 SSO 대체가 아니므로 강한 랜덤 코드 사용 및 실제 운영 전 SSO·요청 제한·감사정책 검토. 미확인 upstream 응답에서는 일부 세션 자원이 뒤늦게 종료될 수 있음.
- 모바일 양방향 협업의 자동 발행, 모바일 화면 캡처 Native MediaProjection, 실제 내장 GGUF LLM, 인물 마스킹/Segmentation 가상 배경은 차기 개발. 현재 회의 영상 전체 흐림 필터는 인물 분리형 배경이 아님.
