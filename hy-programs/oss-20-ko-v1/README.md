# HY 데스크 연구실 · Windows 한국어 자료 13종

공식 한국어 메뉴가 없는 프로그램에 맞춰 만든 자료입니다. 파일명에 적힌 버전을 확인하세요. 실행기와 설정팩은 적용 범위가 정해져 있습니다. 원본 프로그램의 공식 배포물과 구분해서 사용하세요.

- WinCompose와 Buzz는 한국어 리소스를 불러옵니다.
- EcoPaste와 duf는 Windows x64용 한국어 빌드입니다.
- ColorPicker와 Text Grab은 빌드용 파일입니다. Windows x64와 .NET 11 SDK에서 동봉한 빌드 절차를 검증했습니다.
- Fastfetch는 한국어 표시 설정과 보조 실행기를 제공합니다.
- scrcpy, Espanso, GlazeWM, pastel, Difftastic, bottom은 공식 실행 파일에 연결하는 한국어 실행기와 부분 번역 소스를 함께 제공합니다. 여섯 가지 모두 Windows x64에서 빌드했습니다. [프로그램별 확인 결과 및 제한 사항](BUILD-KO.md)을 읽어 보세요. ZIP에는 실행기와 소스 패치가 들어 있으며 검사용 빌드는 포함하지 않았습니다.

배포 파일은 HY 자체 제작 또는 비공식 수정본으로 별도 코드 서명이 없습니다. ZIP 내부의 README-KO.txt에 적용 경로와 원본 링크가 있습니다. 라이선스는 동봉한 각 프로젝트의 조건을 따릅니다.

## [scrcpy v5.2](scrcpy-5.2-HY-ko.zip)

공식 Windows ZIP을 푼 뒤 HY 압축 파일의 HY-KO.exe를 scrcpy.exe 옆에 넣으세요. 한국어 실행기에서 ‘보기 전용’과 ‘소리 끄기’를 고릅니다. 본인 휴대폰에서 이 PC의 USB 디버깅을 승인한 뒤 ‘화면 연결’을 누르면 됩니다.

휴대폰 화면의 언어는 안드로이드 설정을 따릅니다. HY 실행기는 연결 옵션을 한국어로 보여 줍니다. 소스 패치는 scrcpy 도움말 31개를 번역하며 별도 빌드가 필요합니다.

[공식 배포 페이지](https://github.com/Genymobile/scrcpy/releases/tag/v5.2) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-scrcpy-android-usb-mirror/)

## [Buzz v1.4.5](Buzz-1.4.5-HY-ko.zip)

Buzz를 종료합니다. 설치 폴더에서 locale 폴더를 찾고 그 안의 다른 언어 폴더 옆에 압축 파일의 ko_KR 폴더를 놓으세요. 최종 경로가 locale\ko_KR\LC_MESSAGES\buzz.mo가 되면 됩니다. _internal 안에 locale이 있다면 거기가 적용 위치입니다.

한국어 Windows에서 화면 언어를 따로 지정하지 않은 경우에 적용됩니다. 다른 언어로 고정했다면 기존 목록에서 한국어를 고를 수 없습니다. 이때는 ZIP 안의 소스 변경본을 적용해 실행해야 합니다. 녹음 언어는 작업 창에서 별도로 한국어를 선택하세요.

[공식 배포 페이지](https://github.com/chidiwilliams/buzz/releases/tag/v1.4.5) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-buzz-korean-audio-transcription/)

## [Espanso v2.4.1](Espanso-2.4.1-HY-ko.zip)

포터블판은 HY-KO.exe와 match 폴더를 espansod.exe 옆에 두세요. 문구 등록은 트레이 메뉴의 Open config folder에서 연 폴더 안의 match에 hy-korean.yml을 넣고 Reload config를 누르면 됩니다. 메모장에서 영문 입력 상태로 :hyhi를 입력해 보세요.

HY 실행기는 예문 세 개와 등록 목록을 보여 줍니다. 문구 파일만으로는 프로그램의 메뉴가 바뀌지 않습니다. 트레이와 검색 명령 17곳을 번역한 소스 패치도 함께 넣었습니다.

[공식 배포 페이지](https://github.com/espanso/espanso/releases/tag/v2.4.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-espanso-korean-shortcuts/)

## [EcoPaste v2.4.0](EcoPaste-2.4.0-HY-ko.zip)

HY 압축을 별도 폴더에 풀고 기존 EcoPaste를 완전히 종료한 뒤 EcoPaste-KO.exe를 실행하세요. 화면 언어가 자동이면 한국어 Windows에서 한국어로 표시됩니다. 중국어로 고정돼 있다면 설정의 언어 목록에서 English에 해당하는 항목을 고르세요.

이 빌드는 영어 언어 자리에 한국어를 넣었습니다. 클립보드 검색, 즐겨찾기, 설정 등 490개 항목을 번역했고 일부 오류 안내와 외부 구성 요소는 영어로 남습니다. 기존 프로그램과 동시에 실행하지 마세요.

[공식 배포 페이지](https://github.com/ayangweb/EcoPaste/releases/tag/v2.4.0) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-ecopaste-clipboard-search-windows/)

## [Text Grab v4.17.1](Text-Grab-4.17.1-HY-ko.zip)

HY 패치는 Text Grab 4.17.1의 시작 화면과 캡처·편집 메뉴를 번역합니다. Windows x64용 .NET 11 SDK가 있는 PC에서 ZIP을 짧은 경로에 풀고 build-ko.cmd를 실행하세요. 빌드가 끝나면 output 폴더의 Text-Grab.exe를 엽니다.

공식 단일 EXE에 복사하는 방식으로는 적용되지 않습니다. 메뉴와 별개로 한국어를 읽으려면 Windows 언어 옵션에서 한국어 OCR 구성 요소를 설치하고 Text Grab 설정의 ‘언어’에서 인식 언어를 확인하세요. 일부 세부 설정은 영어입니다.

[공식 배포 페이지](https://github.com/TheJoeFin/Text-Grab/releases/tag/v4.17.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-text-grab-windows-screen-ocr/)

## [GlazeWM v3.10.1](GlazeWM-3.10.1-HY-ko.zip)

HY-KO.exe를 GlazeWM의 명령줄용 glazewm.exe가 있는 폴더에 두세요. glazewm.exe --version에 버전이 표시되는 쪽입니다. 기존 창 관리자가 실행 중일 때만 ‘작업 공간 조회’ 또는 ‘설정 다시 읽기’를 사용합니다.

실행기는 창 관리자를 자동으로 시작하지 않습니다. 트레이 메뉴 5개를 한국어로 바꾸는 원본 소스 패치도 포함했습니다. 소스 패치는 다시 빌드해야 적용됩니다.

[공식 배포 페이지](https://github.com/glzr-io/glazewm/releases/tag/v3.10.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-glazewm-window-tiles/)

## [WinCompose v0.9.11](WinCompose-0.9.11-HY-ko.zip)

WinCompose를 종료하고 포터블 압축을 푼 곳에서 wincompose.exe를 찾으세요. 그 옆에 패치의 ko 폴더를 그대로 넣어 ko\language.resources.dll이 되도록 맞춥니다.

다시 실행한 뒤 트레이 아이콘의 Options에서 General → Language → 한국어를 선택하세요. 한국어 Windows에서는 자동 감지도 가능합니다. 메뉴와 설명 128개, 문자 분류 30개를 번역했습니다. 개별 유니코드 이름은 원문이 남을 수 있습니다.

[공식 배포 페이지](https://github.com/samhocevar/wincompose/releases/tag/v0.9.11) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-wincompose-symbols-windows/)

## [Fastfetch 2.73.1](Fastfetch-2.73.1-HY-ko.zip)

fastfetch.exe와 같은 폴더에 HY-ko.jsonc와 HY-KO.exe를 넣고 HY-KO.exe를 여세요. 터미널을 선호하면 같은 폴더에서 .\fastfetch.exe -c .\HY-ko.jsonc를 실행해도 됩니다.

운영체제·커널·프로세서·메모리에 한국어 이름을 붙인 설정팩입니다. 원래 설정은 유지되며 다른 명령의 도움말은 그대로입니다.

[공식 배포 페이지](https://github.com/fastfetch-cli/fastfetch/releases/tag/2.73.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-fastfetch-windows-pc-specs/)

## [pastel v0.12.0](pastel-0.12.0-HY-ko.zip)

pastel.exe 옆에 HY-KO.exe를 넣고 실행하세요. #117D80처럼 색상 코드 여섯 자리를 입력하고 ‘색상 변환’을 누르면 웹 색상 코드, RGB, HSL을 한 번에 볼 수 있습니다.

수치는 pastel의 format 명령으로 계산합니다. 실행기와 별도로 원본의 명령 요약 22곳을 번역한 소스 패치도 넣었습니다. 원본 도움말에 반영하려면 빌드가 필요합니다.

[공식 배포 페이지](https://github.com/sharkdp/pastel/releases/tag/v0.12.0) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-pastel-hex-hsl/)

## [Difftastic 0.72.0](Difftastic-0.72.0-HY-ko.zip)

공식 difft.exe 옆에 HY-KO.exe와 예제 JSON 두 개를 놓으세요. ‘차이점 보기’를 누르면 예제의 테마와 글자 크기가 바뀐 줄이 나옵니다. 내 파일은 ‘원본’과 ‘수정본’으로 하나씩 고릅니다.

창에는 결과 앞부분만 표시됩니다. 긴 비교는 터미널에서 여세요. 원본의 변경 요약과 옵션 도움말을 번역한 소스 패치도 동봉했습니다. 한국어 실행기만 쓰면 별도 빌드가 필요 없습니다.

[공식 배포 페이지](https://github.com/Wilfred/difftastic/releases/tag/0.72.0) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-difftastic-html-changes/)

## [duf v0.9.1](duf-0.9.1-HY-ko.zip)

Windows x64용 HY ZIP을 풀고 HY-KO.exe를 실행하면 로컬 저장 장치의 전체·사용·여유 용량을 조회합니다. 터미널에서는 같은 폴더의 .\duf-ko.exe --only local 명령으로 한국어 표를 볼 수 있습니다.

표 머리글, 장치 구분, 주요 실행 옵션을 원본 소스에서 번역해 빌드했습니다. 명령줄 옵션 이름과 일부 시스템 메시지는 원문을 유지했습니다.

[공식 배포 페이지](https://github.com/muesli/duf/releases/tag/v0.9.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-duf-disk-free-space-windows/)

## [bottom 0.16.1](bottom-0.16.1-HY-ko.zip)

공식 btm.exe 옆에 HY-KO.exe를 두고 실행하세요. ‘간단한 표로 보기’를 선택하면 그래프 없이 시작합니다. 갱신이 너무 잦으면 ‘2초마다 새로 고침’도 선택하고 ‘모니터 열기’를 누르세요.

열린 터미널에서는 Q로 종료합니다. 실행기는 시작 옵션을 번역한 도구입니다. 모니터 안의 프로세스·메모리·디스크 등 제목도 바꾸려면 동봉한 소스 패치로 따로 빌드해야 합니다.

[공식 배포 페이지](https://github.com/ClementTsang/bottom/releases/tag/0.16.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-bottom-terminal-resource-monitor/)

## [ColorPicker 1.4.1](ColorPicker-1.4.1-HY-ko.zip)

이 파일은 ColorPicker 1.4.1용 한국어 소스 패치입니다. Windows에서 .NET 11 SDK를 준비한 뒤 HY ZIP을 짧은 경로에 풀고 build-ko.cmd를 실행합니다. 완료되면 output 폴더의 ColorPicker.exe를 실행하세요.

트레이에서 ‘설정’을 열고 ‘복사할 색상 형식’과 ‘단축키 변경’을 확인하세요. 설정, 최근 색상, 트레이 메뉴를 중심으로 번역했습니다. 공식 배포본을 그대로 실행하면 기존 언어가 나옵니다.

[공식 배포 페이지](https://github.com/martinchrzan/ColorPicker/releases/tag/1.4.1) · [사용법과 화면](https://hydesklab.wordpress.com/2026/12/27/oss-colorpicker-screen-hex/)

