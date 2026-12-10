<p align="center">
  <img src="assets/han-rium-cover.svg" alt="han rium — 한국어 문서 편집기" width="100%">
</p>

<h1 align="center">han rium</h1>

<p align="center">
  <strong>한국어 문서를 만들고 편집하는 독립 문서 편집기</strong><br>
  본문과 표를 다듬고 HWPX로 저장하는 Windows x64 미리보기입니다.
</p>

<p align="center">
  <a href="https://github.com/contentriumkorea/han-rium/releases/latest"><img src="https://img.shields.io/github/v/release/contentriumkorea/han-rium?label=최신%20버전" alt="최신 버전"></a>
  <img src="https://img.shields.io/badge/Windows-x64-3659A8" alt="Windows x64">
  <img src="https://img.shields.io/badge/단계-미리보기-E59C43" alt="미리보기"></p>

<p align="center">
  <a href="#빠르게-시작하기">설치하기</a> ·
  <a href="https://github.com/contentriumkorea/han-rium/releases/latest">다운로드</a> ·
  <a href="#사용-모습">사용 모습</a> ·
  <a href="docs/install.md">설치·업데이트 안내</a>
</p>

---

## 빠르게 시작하기

Windows 10/11 x64와 인터넷 연결이 필요합니다. 온라인 설치기를 실행하려면 .NET Framework 4.7.2 이상이 필요합니다. 설치기는 최신 정식 배포본을 확인해 현재 사용자 계정에 설치합니다.

<p align="center">
  <a href="https://github.com/contentriumkorea/han-rium/releases/latest/download/han-rium-setup.exe"><img src="assets/download-button.svg" alt="han rium 설치기 다운로드" width="300" height="64"></a>
</p>

[포터블 ZIP 받기](https://github.com/contentriumkorea/han-rium/releases/latest/download/han-rium-portable-windows-x86_64.zip) · [자세한 설치 및 업데이트 방법](docs/install.md)

## 현재 할 수 있는 일

| 01 · HWPX 문서 | 02 · 본문 편집 | 03 · 표와 쪽 설정 |
| :--- | :--- | :--- |
| **열고 저장하기** | **한국어 글쓰기** | **기본 구조 다듬기** |
| 새 문서를 만들고 HWPX 파일을 열어 편집한 내용을 저장합니다. | 본문·문단 편집, 찾기와 바꾸기, 실행 취소와 다시 실행을 지원합니다. | 일부 글자·문단·용지 설정, 기본 표 편집, 간단한 여러 구역 간 쪽 탐색을 지원합니다. |

## 사용 모습

<p align="center">
  <img src="assets/hwpx-workflow.svg" alt="HWPX 문서 열기, 본문과 표 편집, HWPX 저장 흐름을 설명하는 도식" width="880">
</p>

**문서를 열고, 내용을 고친 뒤, HWPX로 저장합니다.**

이 그림은 기능 흐름을 설명하는 도식입니다. 실제 프로그램 화면 캡처가 아닙니다.

<details>
<summary><strong>편집 범위 예시 보기</strong></summary>

- 본문 입력과 문단 나누기, 일부 문자·문단 서식
- 참조 순서를 현재 설치 글꼴에 맞춰 거르는 다음·이전 글꼴 순환(Alt+Shift+F/G). 다른 PC의 정확한 순서는 아직 검증되지 않았습니다.
- 문자열 찾기와 바꾸기, Undo와 Redo
- 기본 표 만들기, 셀 이동과 일부 행·열 편집
- 간단한 여러 문서 구역 사이의 쪽 이동·쪽/줄 찾아가기
- HWPX 새 문서, 열기, 저장

지원되는 명령과 검증 범위는 버전마다 추가됩니다. 자세한 현황은 [적용 범위와 제한](#적용-범위와-제한)을 확인하세요.

</details>

## 설치 및 배포

| 배포 형태 | 사용 방법 |
| :--- | :--- |
| 온라인 설치기 | `han-rium-setup.exe`를 실행합니다. 인터넷으로 최신 정식 패키지를 확인한 뒤 사용자 프로필에 설치합니다. |
| 포터블 ZIP | 압축을 풀고 `han-rium.exe`를 실행합니다. 실행 파일·Microsoft 런타임·제3자 고지가 들어 있으며 설치 등록이나 바로가기를 만들지 않습니다. |
| 업데이트 패키지 | `han-rium-windows-x86_64.zip`은 온라인 설치기가 내려받는 본체 파일입니다. 직접 실행하지 않습니다. |

설치 앱은 닫기 버튼을 누르면 알림 영역으로 숨습니다. 트레이 메뉴에서 **han rium 열기**로 다시 열고 **완전히 종료**로 앱을 끝낼 수 있습니다.

## 이렇게 사용하세요

```text
설치기 실행 → HWPX 문서 열기 또는 새로 만들기 → 본문·표 편집 → HWPX로 저장
```

## 적용 범위와 제한

han rium은 한컴 한글과 별도로 개발하는 미리보기 문서 편집기입니다. 한컴 한글의 전체 기능·설정·파일 동작과 동일하지 않습니다. 현재 배포는 HWPX 중심이며 HWP5 문서, 정밀 조판, 개체·검토·보안·매크로와 다수의 고급 설정은 구현 또는 동등성 검증이 끝나지 않았습니다. 중요한 원본 문서는 별도 백업을 보관하고 복사본으로 먼저 확인하세요.

설치기와 실행 파일은 Authenticode 코드 서명되지 않았습니다. Windows에서 게시자를 확인할 수 없는 경고가 나타날 수 있습니다. 보안 경고를 끄지 말고 공식 GitHub 릴리스에서 받은 파일인지와 아래 SHA-256을 확인하세요.

### 파일 해시

| 버전 | 파일 | SHA-256 |
| :--- | :--- | :--- |
| v0.2.1 | `han-rium-setup.exe` | `812AC18D40E5A5165DE4DF689F2A8015390CCE9AE5CFC3E65EA268B34438410D` |
| v0.2.1 | `han-rium-windows-x86_64.zip` | `DDAD54399A176C59452423C866E80088FBB86AB0EADC116DA693ECCCA935EB22` |
| v0.2.1 | `han-rium-portable-windows-x86_64.zip` | `7B3D317ABB8559456CBB392F1BB55881D3068C64BC557DF3CE301B793BA1DF34` |
| v0.2.0 | `han-rium-setup.exe` | `B582E1DC611EEE9688E892C1F7AC1EE8646EB73E7A50F75595CE1C78C99CECF8` |
| v0.2.0 | `han-rium-windows-x86_64.zip` | `060903366AF99DEC3DC34B059548B467FB2F57C75952D972BE5545976ED4012B` |
| v0.2.0 | `han-rium-portable-windows-x86_64.zip` | `0F786034E5D1EA047F409902D51F8783BD758D16D30BCD988BE26B0EBA5F13BA` |
| v0.1.0 | `han-rium-setup.exe` | `E9B5355CE13A239301CE1C192AE259933FB4775D9B8D0A4C8C7495195C809154` |
| v0.1.0 | `han-rium-windows-x86_64.zip` | `8B2BA17D88239DD63DC5016A34D5C39B1BFC881CDB62A485CE4997A4EA445672` |
| v0.1.0 | `han-rium-portable-windows-x86_64.zip` | `9D05644AC55FA3447BF816CA8A98CD663F25710F3ADDD2A08BF691B5BAD345B1` |

<details>
<summary><strong>설치 등록과 검증 범위</strong></summary>

온라인 설치는 현재 Windows 사용자 계정에 설치합니다. 바탕화면·시작 메뉴 바로가기와 Windows 제거 항목을 만들며 관리자 권한이나 작업표시줄 자동 고정을 요청하지 않습니다. 업데이트는 앱의 **정보 → 업데이트 확인**에서 최신 설치기를 내려받아 앱을 닫고 실행하는 수동 방식입니다. 사용자 문서와 앱 설정 폴더는 제거 과정에서 삭제하지 않습니다.

포터블 ZIP에는 실행 파일, Microsoft Visual C++ 런타임 DLL, 제3자 라이선스 고지가 들어 있습니다. 실행 중에는 사용자 프로필 설정을 사용할 수 있으나, 파일을 옮기거나 지워도 설정이 함께 이동하는 방식은 보장하지 않습니다.

이 배포에서 확인한 항목은 Windows x64 릴리스 빌드, PE 런타임 의존성, 세 배포 파일의 구성·SHA-256, 공개 설치기를 통한 실제 설치·기존 프리뷰 갱신 및 설치 등록입니다. 실행 중 UI·트레이 상호작용, 제거 실행, 여러 Windows 버전과 장치에서의 동작, 전체 문서 호환성은 별도 검증이 필요합니다.

제3자 구성요소의 저작권·라이선스 전문은 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다. han rium 소스 코드는 이 배포 저장소에 포함되어 있지 않습니다.

</details>

<details>
<summary><strong>English overview</strong></summary>

han rium is an independent preview document editor for Windows 10/11 x64. It can create, open, edit, and save HWPX documents, with a developing set of text, paragraph, table, and simple multi-section page-navigation features. It is not feature-equivalent to Hancom Hangeul; HWP5 and many advanced layout, object, review, security, macro, and settings workflows remain unsupported or unverified. The online installer fetches the latest stable package and requires .NET Framework 4.7.2 or later. The installer and executable are not Authenticode-signed. The portable package includes the Microsoft runtime and third-party notices.

</details>

---

<p align="center">
  <strong>Contentrium · 콘텐츠리움</strong><br>
  <a href="https://github.com/contentriumkorea/han-rium/releases/latest">Latest release</a> ·
  <a href="THIRD_PARTY_NOTICES.txt">Third-party notices</a>
</p>

<sub>han rium is an independent product. Hancom, Hangeul, HWP, and HWPX are trademarks or product names of their respective owners. This project is not affiliated with or endorsed by Hancom.</sub>

<p align="center">
  <a href="https://contentrium.com/"><img src="assets/contentrium-home.svg" alt="Contentrium 홈페이지" width="280" height="56"></a>
</p>
