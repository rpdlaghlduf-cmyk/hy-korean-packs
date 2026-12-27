# 윈도우 한글 포터블 6종

Windows 10·11 x64용 비공식 부분 번역판입니다. **원하는 ZIP 하나만 받아 모두 풀고 HY-KO.exe를 여세요.** program 폴더는 실행기 옆에 그대로 두세요. Windows에 포함된 .NET Framework를 사용합니다. 컴파일러나 별도 원본 프로그램은 필요 없습니다.

| 프로그램 | ZIP 다운로드 | 용도 | 사용법 |
|---|---|---|---|
| scrcpy 5.2 | [11.2 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/scrcpy-5.2-HY-ko-win-x64.zip) | 휴대폰 화면을 PC로 보기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-scrcpy-android-usb-mirror/) |
| Espanso 2.4.1 | [5.3 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/Espanso-2.4.1-HY-ko-win-x64.zip) | 짧은 입력을 긴 문장으로 바꾸기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-espanso-korean-shortcuts/) |
| GlazeWM 3.10.1 | [9.6 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/GlazeWM-3.10.1-HY-ko-win-x64.zip) | 원할 때 창을 바둑판처럼 정리하기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-glazewm-window-tiles/) |
| pastel 0.12.0 | [0.8 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/pastel-0.12.0-HY-ko-win-x64.zip) | 웹 색상을 RGB와 HSL로 바꾸기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-pastel-hex-hsl/) |
| Difftastic 0.72.0 | [9.3 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/Difftastic-0.72.0-HY-ko-win-x64.zip) | 두 문서에서 바뀐 부분 확인하기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-difftastic-html-changes/) |
| bottom 0.16.1 | [3.0 MiB](https://raw.githubusercontent.com/rpdlaghlduf-cmyk/hy-korean-packs/main/hy-programs/windows-ko-portable-v1/bottom-0.16.1-HY-ko-win-x64.zip) | 프로그램별 CPU와 메모리 사용량 보기 | [그림으로 보기](https://hydesklab.wordpress.com/2026/12/27/oss-bottom-terminal-resource-monitor/) |

[다운로드 검증용 SHA-256](SHA256SUMS.txt) · [원본·수정 소스와 빌드 안내](sources/BUILD.md)

설치가 필요 없는 배포 형태입니다. 일부 프로그램은 사용자 폴더에 설정이나 로그를 남길 수 있습니다. 전부 한국어로 번역된 정식 배포본은 아닙니다. 별도 코드 서명이 없으므로 경고가 나타나면 배포처와 파일을 확인하세요.

## scrcpy 5.2

본인 안드로이드 기기에서 USB 디버깅을 켜고 데이터 전송이 되는 USB 케이블로 신뢰하는 PC에 연결합니다. HY-KO.exe를 열고 ‘화면 연결’을 누른 다음 휴대폰의 연결 요청을 확인하세요. 처음에는 ‘보기 전용’과 ‘소리 끄기’가 켜져 있습니다. 창을 닫으면 화면 전송이 끝납니다.

ADB와 scrcpy 서버, Windows용 DLL을 함께 넣었습니다. 기종에 따라 제조사 USB 드라이버가 필요할 수 있습니다. 한국어 실행기와 도움말 31곳을 번역했습니다. 휴대폰 자체의 언어는 바뀌지 않습니다. 테스트에서는 휴대폰 연결이나 화면 전송을 하지 않았습니다.

## Espanso 2.4.1

기존 Espanso를 먼저 종료하세요. HY-KO.exe에서 ‘등록 목록 조회’로 예문을 보고 ‘문구 확장 시작’을 누릅니다. 키 입력 감지에 동의한 경우에만 메모장을 열고 영문 입력 상태로 :hyhi를 입력하세요. ‘문구 파일 열기’에서 예문을 수정할 수 있습니다. 끝낼 때는 트레이의 ‘Espanso 종료’를 선택하세요.

예문과 설정은 program 폴더의 .espanso 안에 저장됩니다. 트레이와 일부 명령을 번역한 경량판으로, 검색창과 입력 폼을 제공하는 Modulo는 제외했습니다. 공식 v2.4.1 소스의 내부 버전은 2.4.0입니다. 별도 설정 경로와 예문 목록만 검증했고 실제 키 입력 감지는 켜지 않았습니다.

## GlazeWM 3.10.1

다른 GlazeWM을 먼저 종료하세요. HY-KO.exe의 ‘설정 폴더 열기’로 config.yaml을 확인한 다음 ‘창 관리 시작’을 누르면 현재 창 배치와 단축키가 바뀝니다. 기본 설정에서 Alt + Shift + P는 일시 정지, Alt + Shift + E는 종료입니다. 설정을 편집한 뒤에는 트레이에서 ‘설정 다시 읽기’를 누르세요.

트레이 메뉴 5개를 번역했고 창 복구 보조 프로그램을 함께 넣었습니다. 기본 설정에서 Zebar 자동 실행과 종료를 뺐습니다. 포터블 설정을 쓰려면 HY-KO.exe로 시작하고 ‘Windows 시작 시 실행’은 꺼 두세요. 사용자 폴더에 오류 로그가 남을 수 있습니다. 창 배치를 실제로 바꾸는 기능은 시험하지 않았습니다.

## pastel 0.12.0

HY-KO.exe를 열고 여섯 자리 색상 코드 #117D80을 입력한 다음 ‘색상 변환’을 누르세요. 색상 견본과 HEX, RGB, HSL 값이 함께 나옵니다. 다른 색으로 바꾸려면 입력값을 고쳐 다시 누르면 됩니다.

한국어 실행기와 명령 설명 22개를 번역했습니다. 명령줄로 쓰려면 program 폴더에서 pastel.exe --help를 실행하세요. 색상 이름 등 일부 출력은 영어입니다.

## Difftastic 0.72.0

HY-KO.exe를 열면 동봉한 before.json과 after.json이 선택됩니다. ‘차이점 보기’를 눌러 예제를 확인하세요. ‘원본’과 ‘수정본’에서 직접 파일 두 개를 골라도 됩니다. 두 파일을 비교할 뿐 원본을 고치지 않습니다.

한국어 실행기와 변경 요약, 일부 도움말을 번역했습니다. 긴 출력은 실행기에 앞부분만 표시됩니다. 전체 결과가 필요하면 program 폴더의 difft.exe로 두 파일을 비교하세요.

## bottom 0.16.1

HY-KO.exe에서 ‘간단한 표로 보기’ 여부와 새로 고침 주기를 고르고 ‘모니터 열기’를 누르세요. 그래프를 함께 보려면 간단한 표 선택을 해제하세요. 모니터 창에서 ? 키로 도움말을 열고 Esc로 닫습니다. Q를 누르면 종료됩니다.

프로세스, 메모리, 온도, 디스크, 네트워크 등 주요 화면 제목과 도움말 일부를 번역했습니다. 설정은 program 폴더의 bottom.toml을 씁니다. 센서 표시 여부는 기기마다 다릅니다.

## 확인한 내용

2026년 12월 27일 Windows x64에서 한글과 공백을 넣은 경로에 여섯 ZIP을 각각 풀었습니다. 빌드 도구 경로 없이 각 실행기와 프로그램 버전, 한국어 표시를 확인했습니다. scrcpy의 ADB 버전, Espanso의 포터블 경로와 문구 3개, GlazeWM의 시작 옵션, pastel의 색 변환, Difftastic의 예제 비교, bottom의 터미널과 도움말을 검사했습니다. Microsoft Defender 검사에서 여섯 ZIP에 탐지된 항목은 없었습니다. 검사 시점의 결과이며 안전을 보증하지 않습니다.

각 프로그램의 라이선스와 변경 기록은 배포본의 docs 폴더에 있습니다.

