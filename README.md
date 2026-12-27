# WebtoonForge · 웹툰포지

컷 이미지를 순서대로 배치하고 말풍선, 효과음, 여백을 편집해 세로로 긴 웹툰을 만드는 Windows용 편집기입니다.

**[Windows x64 포터블 ZIP 다운로드 · v0.5-preview.4](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.4/WebtoonForge-v0.5-preview.4-win-x64-portable-singlefile.zip)**　[사용 안내](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.4/USER_GUIDE_KO.md) · [변경 내역](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.4/CHANGELOG.md) · [릴리스와 체크섬](https://github.com/sogwangsang/WebtoonForge/releases/tag/v0.5-preview.4)

![웹툰포지 예제 원고에서 말풍선의 대사와 꼬리를 편집하는 화면](editor.png)

## 시작하기

1. 위 포터블 ZIP을 받아 쓰기 가능한 새 폴더에 **전부 압축 해제**합니다.
2. `WebtoonForge.exe`를 실행합니다. 별도 설치나 .NET SDK가 필요 없습니다.
3. **이미지로 시작**에서 그림과 순서를 확인한 뒤 프로젝트를 만듭니다. 기본 저장 위치는 `output` 폴더입니다.
4. 기존 원고는 **프로젝트 열기**, 연습용 원고는 **도움말 → 웹툰 예제 열기**로 시작합니다.

> **업데이트 전에 프로젝트 폴더를 복사해 두세요.** 새 도장으로 편집해 저장한 프로젝트는 이전 버전에서 열 수 없습니다. 이전 실행 폴더도 보관해 주세요.

## 편집 도구

| 작업 | 사용 방법 |
| --- | --- |
| 긴 원고 편집 | **컷 나누기**로 나눈 다음 사이에 새 컷을 넣습니다. 오른쪽 **이미지**에서 크롭과 회전을 조절합니다. |
| 대사와 손글씨 | 말풍선을 더블클릭해 바로 입력합니다. 모양과 꼬리를 조절하고 글자마다 위치·각도·크기·색을 바꿉니다. |
| 이펙트 | 분류를 펼쳐 효과음, 스티커, 집중선, 망점, 모자이크 등을 고르고 **삽입**을 누르거나 원고로 드래그합니다. |
| 배경 보정 | 단색은 **스포이드**와 **대사 가리기**로 메웁니다. 무늬가 있으면 **도장**으로 같은 컷의 깨끗한 곳을 클릭한 뒤 고칠 곳을 드래그합니다. |
| 선택과 복사 | **보기 → 말풍선·이펙트 번호 표시**로 레이어와 대조합니다. Ctrl+C로 복사한 뒤 원하는 위치에 마우스를 놓고 Ctrl+V로 붙입니다. |
| 이미지 저장 | **내보내기 → 고화질 원본 보관**에서 PNG·JPG·WebP를 고릅니다. 기본은 무손실 PNG입니다. 스마트 분할을 끄면 형식별 크기 한도 안에서 한 장으로 저장합니다. |

## 배포 안내

- 이 저장소에서 프로그램과 사용 안내는 [Releases](https://github.com/sogwangsang/WebtoonForge/releases)로 배포합니다. **Assets**에서 이름이 `win-x64-portable-singlefile.zip`으로 끝나는 파일을 받으세요.
- ZIP에는 단일 실행 파일, 안내문, 변경 내역, 예제, 라이선스가 들어 있습니다. 첫 실행 시 내장 런타임이 Windows 임시 폴더에 풀립니다.
- [감자꽃마을](https://github.com/google/fonts/blob/main/ofl/gamjaflower/OFL.txt)과 [나눔손글씨 펜](https://github.com/google/fonts/blob/main/ofl/nanumpenscript/OFL.txt)을 SIL Open Font License 1.1에 따라 포함했습니다. 각 글꼴의 저작권 표시와 라이선스 전문은 ZIP의 `licenses/HandFonts` 폴더에 있습니다.
- 코드 서명되지 않은 개발 프리뷰입니다. 별도의 새 Windows 환경에서는 아직 검증하지 않았습니다. ZIP의 SHA-256은 [SHA256SUMS.txt](https://github.com/sogwangsang/WebtoonForge/releases/download/v0.5-preview.4/SHA256SUMS.txt)에서 확인할 수 있습니다.
