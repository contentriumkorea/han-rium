# han rium

한글 2024 13.0.0.711의 동작을 분석하며 개발하는 Rust 문서 편집기다. **현재 개발 중이며 원본 한글과 모든 기능·설정·디자인이 동일한 완성품은 아니다.**

현재 HWPX 새 문서·열기·저장, 기본 본문/문단 편집과 문단 경계 선택·치환·여러 줄 붙여넣기, 단순 다중 구역 쪽 이동, 문자·문단·용지 서식의 일부, 언어별 글꼴과 한글 2024 참조 PC의 다음/이전 글꼴 순환, 기본 표와 셀 블록·병합·줄/칸 분할·행 추가·줄/칸 삭제의 일부, Tab 셀 이동 환경 설정, 문자열 찾기/바꾸기, Undo/Redo를 구현했다. 글꼴 순환은 참조 PC에서 관찰한 1,372개 순서를 현재 설치 글꼴에 맞춰 필터링하며, 다른 글꼴 목록의 정확한 순서는 미검증이다. PDF는 일부 보존 줄 배치와 제한된 독립 조판을 지원하며, 한 줄 텍스트 전용 SQUEEZE 문단과 표 셀의 넘치는 폭을 PDF에서 가로 축소한다. 다중 줄·개체 혼합은 거부한다. PDF·인쇄 전체 동등성은 검증되지 않았다. 고급 대화상자의 미지원 옵션은 비활성 상태다. HWP5·개체·검토·보안·매크로·대부분의 환경 설정, 실제 IME·교차 구역/셀 선택·마우스 범위 선택·정확한 조판 등의 구현과 비교 검증이 남아 있다.

## 실행과 검사

소스와 빌드는 모두 현재 프로젝트 안에 둔다. 외부 `CARGO_TARGET_DIR`을 설정하지 않는다.

```powershell
cargo build --offline
cargo test --offline --all-targets
cargo run --offline
# 또는 HWPX를 지정한다.
cargo run --offline -- "문서.hwpx"
```

개발 실행 파일은 `target/debug/han-rium.exe`다. 오프라인 명령은 의존성이 이미 준비된 이 환경을 기준으로 한다. 다른 환경에서는 `Cargo.lock`에 고정된 의존성을 먼저 받아야 한다.

현재 읽기 전용으로 여는 구조와 저장 보존 경계는 [문서 엔진 경계](docs/engine-boundaries.md)에 있다. 수정하지 않은 HWPX는 원본 바이트를 유지하며, 알려진 내용 손실과 파일 외부 변경은 저장을 차단한다. 이것이 모든 문서의 완전한 호환성을 뜻하지는 않는다.

## 분석과 구현 상태

- [세부 기능 탐색](AI%20Worklog/한글%20딥%20분석/한글%20세부%20기능%20탐색.html): 도움말·명령·단축키·API·대화상자 설정과 한국어 설치 XML 차이 검색.
- [딥 분석 보고서](AI%20Worklog/한글%20딥%20분석/한글%202024%20딥%20분석%20보고서.md): 분석 근거, 실제 확인한 경로, 남은 작업.
- [명령별 호환성 대장](docs/compatibility.json): 부분 구현과 미구현, 동등성 검증 여부를 구분.
- `AI Worklog/한글 딥 분석/조사.cany`: Craft Anything 조사·발견·미해결 질문·근거 원장.

원본 프로그램의 실행 파일·DLL·아이콘·글꼴·역컴파일 소스는 제품에 포함하지 않는다. `AI Worklog`의 참조 자료는 분석용이며 앱/배포물과 구분한다. 제품 엔진은 독립 Rust 코드와 오픈소스 의존성을 사용하며 한글 COM에 의존하지 않는다.

실행 중인 개발 빌드를 유지하며 검사할 때는 `cargo test --offline --target-dir target/verification --all-targets`와 `cargo build --offline --target-dir target/verification`을 사용한다. 이 경로도 현재 프로젝트 안에 있다.

앱 설정의 기본 저장 위치는 운영체제의 앱 데이터 영역이다. `HAN_RIUM_PROFILE_PATH`로 별도 시험 파일을 지정할 수 있으며, 작업 기록의 시험 런처는 프로젝트 안의 프로필 파일을 사용한다. 소스·빌드 캐시는 프로젝트 안에 유지한다.

선택적 화면 검사 도구는 `cargo build --offline --features visual-check --bin han-rium-visual-check`로 빌드한다. 실행 인수는 새 시험 HWPX와 새 PPM의 절대경로이며 선택적으로 `block`, `merge`, `split`, `clamped`, `split-applied`, `delete`, `delete-applied`, `text-selection`, `text-format` 등을 덧붙일 수 있다. 인수 경로에 이미 있는 파일은 거부하며, 숨긴 비활성 창에서 자체 프레임버퍼를 저장하고 종료한다. `text-format`는 이번에 만든 시험 문서에 서식을 적용하고 같은 경로에 저장·재열기한다. `split-applied`, `delete-applied`, `text-format`는 자체 egui 입력으로 적용하며 Windows 입력은 보내지 않는다. 기본 실행 파일이나 패키징 대상에 추가하지 않는다.

표 안에서 F5로 셀 블록을 시작하고, 한 번 더 F5를 누른 뒤 방향키로 범위를 넓혀 M으로 합칠 수 있다. S는 셀 나누기, F7/F8은 칸/줄 선택, Esc는 해제다. 자세한 현재 동작과 제한은 [표 편집 안내](docs/table-editing.md)에 있다.

문단 경계를 포함한 Shift+좌우 선택·삭제·치환·일반 텍스트 복사/붙여넣기는 [본문 편집 안내](docs/text-editing.md)에 있다. 다중 문단 글자·문단 서식도 연결했다. 혼합 값 표시·UI의 같은 값 명시 적용과 실제 Windows IME의 동등성 검증은 남아 있다.

혼합 서식 입력란과 명시 적용을 보완했다. 현재 전체151개 검사와 숨김 화면 검증은 통과했으며, 원본과 모든 기능이 동일한 상태는 아니다. 최신 검증 범위는 [IME 조합 입력](docs/ime.md)과 `AI Worklog/한글 딥 분석/다문단 IME 최종 검증 요약.json`에 기록했다.

문단 끝 서식의 입력·Enter·강조·치환 상속을 보완했다. 원본51편집조건과5개 모두 바꾸기 조건을 대조했고, 상세 범위와 남은 질문은 `AI Worklog/한글 딥 분석/끝 서식 구현 검증 요약.json`에 기록했다.

줄별 글자 높이·마지막 줄의 끝 서식·고정/비율 줄 간격과 단위를 보완했다. 원본 29개 저장 줄 캐시와 현재 검증 범위는 [문단 줄 배치](docs/paragraph-layout.md)에 있다.

음수 줄 간격의 읽기·실제 편집·저장과 위로 진행하는 줄 배치를 지원한다. 사용 중인 HWPX 코덱의 작은 수정본과 원본 해시·라이선스는 `src/dependencies/hwpforge-smithy-hwpx/`에 보존했다.

위·아래/Home/End와 Shift 선택을 시각 줄 이동 엔진에 연결했다. 원본 자동화228조건과 Shift 없는 Windows 키114조건을 대조했다. 실제 Home/End의 가로 목표 초기화와 ‘글꼴에 어울리는 빈칸’의 폭을 반영했다. Shift 키 전달과 커닝의 추가 검증 범위는 [시각 줄 이동](docs/text-navigation.md)에 있다. 현재59개 명령이 부분 구현 상태이며 전수 동등성은 아직 미완료다.

빈칸 폭과 커닝을 같은 글자 조판 경로에서 처리하도록 보완했다. 원본의 두 페이지 이미지와 네 옵션 조합·첫 공백을 비교하고 적용/취소/저장/Undo를 검사했다. 세부 범위와 남은 절대 픽셀 차이는 [글자 간격](docs/typography.md)에 기록했다.

조합 중인 한글을 확정 문서와 분리해 취소·저장·Undo/Redo·중첩 표 입력을 보완했다. 실제 Windows IME 후보 창과 종료 이벤트 순서의 원본 대조는 남아 있다. 화면 검사의 `ime-preview`와 `ime-commit` 모드는 앱 내부 이벤트만 주입하며 시스템 입력을 보내지 않는다.

여러 문단 조합을 본문에 표시하고 이동한 표·뒤 문단의 위치와 기존 글자 서식을 보존하도록 보완했다. 빈 Preedit 뒤 확정 범위도 유지한다. 이전 화면 검사의 숨김 표기는 설정만 근거로 했음을 정정한다. 현재는 eframe의 초기 숨김 요청을 보완하고 실제 Windows 편집 창의 숨김·비전경을 조회했다. 상세 범위와 미완료 사항은 [IME 검증](docs/ime.md)에 있다.

## 현재 공개 배포

[han rium v0.3.9 — 스타일 안전 삭제](https://github.com/contentriumkorea/han-rium/releases/tag/v0.3.9)은 문단 스타일을 대체 스타일로 바꾸어 삭제하는 경로를 추가했다. 같은 글자 모양을 쓰는 텍스트가 확인되면 글자 스타일 삭제를 막아 서식 손실을 예방한다. 글자 스타일 적용 출처를 문서 모델에서 식별할 수 없어 삭제 범위가 제한되며, 한글 2024 UI·문서 동등성은 미검증이다.

| 파일 | 크기 (bytes) | SHA-256 |
| :--- | ---: | :--- |
| `han-rium-setup.exe` | 209,408 | `153e72511d1076cb033dcf11221f6d2b4945a01ade06985d4b5be640dc9290ea` |
| `han-rium-windows-x86_64.zip` | 11,755,701 | `ea9a5b0b872be7b1343568510570dc438c819b246d4dfed3ada45b57c729f692` |
| `han-rium-portable-windows-x86_64.zip` | 11,841,202 | `b8afa2f88123458ec7ddada1070f0bfc189bbb004270a040b05bea0d68d17d95` |

Release 빌드, 잠금 의존성 `cargo check --offline --locked -j 1 --bin han-rium`과 ZIP CRC 검사를 통과했다. GitHub 정식 릴리스 자산 digest·크기는 로컬 산출물과 일치한다. 온라인 설치기가 최신 정식 릴리스에서 0.3.9를 받아 설치했고 Windows 등록·바로가기·설치 바이너리 해시를 확인했다. 기능 대장은 1,988개 중 partial 282, pending 1,706, parity verified 0이다. Windows 실행 파일은 Authenticode 서명되지 않았다.
