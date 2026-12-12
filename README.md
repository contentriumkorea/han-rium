<p align="center">
  <img src="assets/han-rium-cover.svg" alt="han rium — 한국어 문서 편집기" width="100%">
</p>

<h1 align="center">han rium</h1>

<p align="center">
  <strong>한국어 문서를 만들고 편집하는 독립 문서 편집기</strong><br>
  본문·표 편집과 HWPX 저장을 지원하고, 일부 문서에서 쪽 번호와 기본 머리말·꼬리말을 표시하는 Windows x64 미리보기입니다.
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
- 표 세로 블록의 제한된 행 정렬: 한 열의 텍스트를 기준으로 행 전체를 옮깁니다. 병합 셀·머리글은 거부하며 한글 원본 동등성은 미검증입니다.
- 전체 행을 선택한 표에서 논리 열 너비를 균등 배분합니다. 일부 병합 구조와 셀 영역 정보가 있는 표는 거부하며, 한글 원본 동등성은 미검증입니다.
- 전체 폭 직사각형 행 선택에서 명시 높이 합계를 보존하며 셀 높이를 균등 배분합니다. 자동 높이, 병합 셀, 셀 영역 정보가 있는 표는 거부하며, 한글 원본 동등성은 미검증입니다.
- 사용자 설정에서 한글 2016/MS Office 2016 단축키 프로필, 명령별 조합, han rium 전용 JSON 모음을 편집할 수 있습니다. 프로필별 입력 모드만 노출하며 필드 전용·네이티브 한글 모음은 미지원입니다.
- 간단한 여러 문서 구역 사이의 쪽 이동·쪽/줄 찾아가기
- 현재 쪽·전체 쪽 수 필드를 페이지에 표시하고, 10쪽 이상과 여러 구역의 전체 쪽수를 계산합니다. 단·세로쓰기 등 복합 배치와 한글 원본 동등성은 미검증입니다.
- 단순 머리말·꼬리말 문단을 페이지 윤곽 보기에서 표시하고 홀짝 쪽 범위와 본문 앵커를 반영합니다. 편집 대화상자·바탕쪽·복합 개체는 미지원입니다.
- 책갈피 대화상자에서 본문·표 책갈피를 목록으로 보고 이름순/삽입순 정렬, 포인트·한 문단 블록 삽입, 이동·이름 변경·삭제를 할 수 있습니다. 머리말·꼬리말·각주·바탕쪽 및 한글 2024 동등성은 미구현 또는 미검증입니다.
- PDF 내보내기는 일부 보존 줄 배치와 제한된 독립 조판을 지원합니다. 한 줄 텍스트 전용 SQUEEZE 문단과 표 셀을 자연 폭이 넘으면 가로 축소해 한 줄에 맞춥니다. 다중 줄 캐시, 이미지·중첩 표 등 개체가 포함된 SQUEEZE 셀은 거부하며 PDF·인쇄 전체 동등성은 검증되지 않았습니다.
- Ctrl+1–Ctrl+0 문단 스타일 단축키로 커서 문단 또는 텍스트 다문단 선택에 스타일을 적용합니다. 같은 스타일의 직접 서식 덮어쓰기 확인은 부분 구현이며 한글 원본 동등성은 미검증입니다.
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

### 현재 정식 배포 파일 해시

| 버전 | 파일 | SHA-256 |
| :--- | :--- | :--- |
| v0.3.3 | `han-rium-setup.exe` | `004C20C2DF75DFF46F6001D587601F0E4EACDCA43BAF4587CA0E8C9FB8F7D2A` |
| v0.3.3 | `han-rium-windows-x86_64.zip` | `015455E713D48D142D06E05FF6C73C0A25E4902716A048D7600FECA6F8CE3DFF` |
| v0.3.3 | `han-rium-portable-windows-x86_64.zip` | `21B27331A894C64B7A69C5D4A782667CF1D1394AA494393A5EFB0FF02F8DAE15` |

<details>
<summary><strong>설치 등록과 검증 범위</strong></summary>

온라인 설치는 현재 Windows 사용자 계정에 설치합니다. 바탕화면·시작 메뉴 바로가기와 Windows 제거 항목을 만들며 관리자 권한이나 작업표시줄 자동 고정을 요청하지 않습니다. 업데이트는 앱의 **정보 → 업데이트 확인**에서 최신 설치기를 내려받아 앱을 닫고 실행하는 수동 방식입니다. 사용자 문서와 앱 설정 폴더는 제거 과정에서 삭제하지 않습니다.

포터블 ZIP에는 실행 파일, Microsoft Visual C++ 런타임 DLL, 제3자 라이선스 고지가 들어 있습니다. 실행 중에는 사용자 프로필 설정을 사용할 수 있으나, 파일을 옮기거나 지워도 설정이 함께 이동하는 방식은 보장하지 않습니다.

v0.3.3에서 확인한 항목은 오프라인 릴리스 빌드, x64 실행 파일·설치기·업데이트 ZIP·포터블 ZIP의 구성·CRC·크기·SHA-256입니다. `cargo check`와 테스트 코드 형 검사는 통과했지만, 추가한 책갈피 시험 함수는 Dropbox 경로의 Cargo 임시 archive 잠금(OS error 32) 때문에 실행하지 못했습니다. 온라인 설치기의 실제 다운로드·첫 설치·기존 설치 업데이트·제거와 책갈피 UI 동작은 아직 실행 검증하지 않았습니다. 설치된 han rium이 열려 있어 새 버전 설치도 대기 중입니다. 실행 중 UI·트레이 상호작용, 여러 Windows 버전과 장치에서의 동작, 전체 문서 호환성도 별도 검증이 필요합니다.

제3자 구성요소의 저작권·라이선스 전문은 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다. han rium 소스 코드는 이 배포 저장소에 포함되어 있지 않습니다.

</details>

<details>
<summary><strong>English overview</strong></summary>

han rium is an independent preview document editor for Windows 10/11 x64. It can create, open, edit, and save HWPX documents, with a developing set of text, paragraph, table, simple multi-section page-navigation, and limited page-number and header/footer rendering features. It is not feature-equivalent to Hancom Hangeul; HWP5 and many advanced layout, object, review, security, macro, and settings workflows remain unsupported or unverified. The online installer fetches the latest stable package and requires .NET Framework 4.7.2 or later. The installer and executable are not Authenticode-signed. The portable package includes the Microsoft runtime and third-party notices.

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
