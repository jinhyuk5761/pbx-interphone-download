# Mini PBX 관리 콘솔 — 다운로드

Windows용 미니 SIP 서버(PBX) 관리 콘솔 실행 파일 배포 저장소입니다.
(Python 설치 없이 바로 실행)

## ⬇️ 다운로드

오른쪽 **[Releases](../../releases/latest)** 에서 최신 `pbx_gui.exe` 를 받으세요.

## 사용법

1. `pbx_gui.exe` 실행
2. 방화벽 팝업이 뜨면 **허용** (UDP 5060 / TCP 8088)
3. IP 전화기·앱의 SIP 서버(Proxy) 주소를 **이 PC의 IP** 로 설정 → 등록되면 통화 가능

## 참고

- Windows 11 의 Smart App Control 이 켜져 있으면 서명 없는 exe 실행이 차단될 수 있습니다(끄면 실행 가능).
- FCM 푸시 기능을 쓰려면 Firebase 서비스계정 키 파일이 추가로 필요합니다(미포함). 없어도 등록/통화는 정상 동작합니다.
- 소스코드는 비공개로 관리됩니다.
