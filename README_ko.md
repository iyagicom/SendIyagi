# SendIyagi

**중간 서버 없는 P2P 파일 공유 — 파일도 폴더도 PC 에서 PC 로 바로, 보내면서 채팅까지. Windows·Linux.**

[English](README.md) · [한국어](README_ko.md)

![SendIyagi](sendiyagi2.png)

## 왜 SendIyagi 인가

- **내 PC 에서 상대 PC 로 바로.** 파일이 두 컴퓨터 사이를 곧장 오갑니다. 클라우드에 올릴 필요도, 중간 업체의 용량 제한도, 가입도 없습니다.
- **폴더째 그대로.** 폴더를 끌어다 놓으면 받는 쪽에 같은 구조로 들어갑니다.
- **다른 PC 를 알아서 찾습니다.** 같은 네트워크에서 SendIyagi 를 켠 컴퓨터가 저절로 목록에 뜨고, 클릭하면 연결됩니다.
- **인터넷 너머로도.** UPnP 로 공유기 포트를 알아서 열고, 외부 IP 를 복사하기 좋게 보여 줍니다.
- **연결이 끊겨도 큰 파일이 살아남습니다.** 받는 쪽이 알아서 다시 시도하고, HTTP 업로드는 끊긴 곳부터 이어 갑니다.
- **보내면서 대화.** 최대 20명이 글자·이미지로 채팅합니다.

## 기능

### 전송
- TCP 로 직접 주고받는 P2P 전송 — 중계 서버 없음
- 파일·폴더 끌어다 놓기, 폴더 구조 그대로
- 여러 명이 동시에 받기
- 실시간 전송 속도, 자동 재시도

### 상대가 브라우저로 보내기
- 내장 HTTP 업로드 서버 — 상대는 웹 브라우저만 있으면 파일을 보낼 수 있습니다
- 조각 업로드·이어 올리기, 업로드 키(비밀번호) 선택

### 네트워크
- 같은 네트워크 자동 발견, 클릭 한 번 연결
- 인터넷 전송용 UPnP 포트 열기, 외부 IP 표시

### 채팅
- 글자·이미지 채팅, 최대 20명
- 한국어/영어 화면, 자동 선택

![](sendiyagi3.png)

## 다운로드

**[⬇ 최신 버전 받기](https://github.com/iyagicom/SendIyagi/releases/latest)**

| 내 시스템 | 받을 파일 |
|---|---|
| Windows 10 / 11 | [Microsoft Store](https://apps.microsoft.com/search?query=SendIyagi) |
| 우분투 · 데비안 | `.deb` |
| 그 밖의 리눅스 | `.AppImage`(설치 없이 실행) 또는 `.zip` |

```bash
sudo apt install ./sendiyagi_*_amd64.deb     # 우분투 / 데비안
```

## 라이선스

[라이선스](LICENSE) · [개인정보 처리방침](privacy-policy.md)
