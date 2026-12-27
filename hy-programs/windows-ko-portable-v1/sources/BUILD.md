# HY 데스크 연구실 · Windows 한글 포터블 소스

2026-12-27 · 비공식 부분 번역판 · Windows x64

실행만 하려면 [상위 폴더](../)에서 해당 프로그램의 ZIP 1개를 받으세요. 이 폴더는 원본, 수정 소스와 빌드 방법을 확인하는 분을 위한 자료입니다.

## 파일 안내

- GlazeWM, Espanso, scrcpy의 이름에 source가 붙은 ZIP은 해당 버전의 수정된 소스입니다. CHANGES.txt에 변경한 파일을 기록했습니다. Windows 클라이언트 실행 파일과 별개인 HY-KO.exe의 소스는 각 프로그램 배포 ZIP의 docs/HY-source에도 있습니다.
- 나머지 세 가지는 아래 원본에 배포 ZIP의 docs/overlay 안 파일을 동일한 경로로 합칩니다. 한국어 설명과 메뉴에 한정한 수정입니다.
- [DEPENDENCIES.json](DEPENDENCIES.json)에는 프로그램별 Rust 의존성 이름, 버전, 원본 소스 주소와 SHA-256이 있습니다. archive가 있는 소스는 이 폴더의 해당 ZIP에서도 받을 수 있습니다. rust-sources 파일들은 각각 독립된 ZIP입니다. 안의 .crate는 gzip으로 압축한 tar 소스 아카이브입니다. Espanso와 GlazeWM의 Windows 빌드에 사용한 의존성, colored 및 tree-sitter-newick의 원본 소스 사본을 함께 제공합니다.
- 각 배포본의 docs/licenses에 적용되는 라이선스와 고지를 넣었습니다. GlazeWM과 Espanso의 수정 소스는 동봉한 GPL 조건으로, HY 실행기는 MIT 조건으로 제공합니다. 각 원작자의 공식 빌드와 구분해 주세요.

## 공통 환경

- Rust 1.101.0, x86_64-pc-windows-gnu, GCC 16.2.0. GlazeWM은 2026-12-27 nightly 1.103.0을 사용합니다.
- RUSTFLAGS에 -Clink-self-contained=yes와 --remap-path-prefix=작업폴더=HY를 설정했습니다. CARGO_PROFILE_RELEASE_OPT_LEVEL=1, CARGO_PROFILE_RELEASE_LTO=off, CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16, CARGO_PROFILE_RELEASE_STRIP=symbols, CARGO_PROFILE_RELEASE_DEBUG=0. 경로 및 도구 버전에 따라 바이너리 해시는 달라질 수 있습니다.
- HY 실행기는 Visual C# 컴파일러로 docs/HY-source에서 다음과 같이 빌드합니다. 실행 파일은 program 폴더와 나란히 둡니다.

~~~bat
"%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /target:winexe /optimize+ /platform:x64 /out:HY-KO.exe HY-KO.cs
~~~

## GlazeWM 3.10.1

[수정 소스](GlazeWM-3.10.1-HY-ko-win-x64-source.zip) · [원본](https://github.com/glzr-io/glazewm/tree/v3.10.1)

VERSION_NUMBER=3.10.1을 환경 변수로 지정한 뒤 프로젝트 루트에서 두 명령을 실행합니다. 생성된 glazewm.exe와 glazewm-watcher.exe를 program에 놓습니다. 실행기에서는 program/config.yaml의 절대 경로를 start --config에 전달합니다. 이 설정은 원본 예제의 Zebar 시작 및 종료 명령을 비워 둔 것입니다.

~~~text
cargo +nightly build --release --locked -p wm --bin glazewm
cargo +nightly build --release --locked -p wm-cli -p wm-watcher
~~~

## Espanso 2.4.1

[수정 소스](Espanso-2.4.1-HY-ko-win-x64-source.zip) · [원본과 미사용 선택 모듈](https://github.com/espanso/espanso/tree/v2.4.1)

내부 버전은 원본 espanso/Cargo.toml의 2.4.0 그대로입니다. Modulo 및 그 전용 wxWidgets 아카이브를 제외했습니다. MinGW 환경에서 Windows 시스템의 gdiplus.dll을 대상으로 gendef와 dlltool을 사용해 가져오기 라이브러리를 만듭니다. 아래 gdi 폴더는 컴파일에만 쓰입니다.

~~~bat
mkdir gdi
pushd gdi
gendef "%WINDIR%\System32\gdiplus.dll"
dlltool -m i386:x86-64 -d gdiplus.def -l libgdiplus.a -D gdiplus.dll
popd
cargo rustc --release --locked -p espanso --bin espanso --no-default-features --features native-tls -- -L "native=%CD%\gdi"
~~~

espanso.exe를 program/espansod.exe로 복사하고 portable/.espanso를 program에 함께 둡니다. 실행기는 별도 동의 후 daemon 명령을 전달합니다. 입력 폼과 검색창은 제공하지 않습니다.

## scrcpy 5.2

[수정 소스](scrcpy-5.2-HY-ko-win-x64-source.zip) · [공식 Windows 파일](https://github.com/Genymobile/scrcpy/releases/tag/v5.2) · [원본 빌드 스크립트](https://github.com/Genymobile/scrcpy/tree/v5.2/app/deps)

수정 소스 ZIP의 build/scr40.py는 Windows 클라이언트 컴파일에 사용한 스크립트입니다. 별도 작업 폴더에서 다음 구조를 준비하고 Python 3으로 실행합니다. 공식 서버, ADB 및 공유 라이브러리는 수정하지 않았습니다. 프로그램은 교체 가능한 FFmpeg 및 libusb DLL과 동적으로 연결합니다.

- src/scrcpy/scrcpy-5.2 안에 프로젝트를 둡니다. bin/scr40/scrcpy-win64-v5.2에 공식 Windows x64 ZIP을 풉니다.
- dev/w64devkit/bin에는 GCC, windres 등 w64devkit 2.12.1 도구를 둡니다.
- dev/ff에는 [FFmpeg 9.1](ffmpeg-9.1.tar.xz)의 소스 루트, dev/sdl에는 [SDL 3.4.22](https://github.com/libsdl-org/SDL/releases/tag/release-3.4.22)의 소스 루트를 둡니다. dev/usb/libusb/libusb-1.0/libusb.h는 [libusb 1.0.30](libusb-1.0.30.tar.gz)의 libusb/libusb.h입니다. qa 디렉터리를 만듭니다. FFmpeg가 사용하는 [dav1d 1.5.5](dav1d-1.5.5.tar.xz)와 라이브러리별 구성 스크립트는 원본 app/deps를 참조하세요.
- 생성된 scrcpy-ko.exe를 program/scrcpy.exe로 복사하고 공식 ZIP의 DLL, adb.exe, scrcpy-server, PNG 파일을 함께 둡니다. [Android 플랫폼 도구](https://developer.android.com/tools/releases/platform-tools)의 고지는 배포본에 포함했습니다.

## pastel, Difftastic, bottom

[pastel 0.12.0](https://github.com/sharkdp/pastel/tree/v0.12.0) · [Difftastic 0.72.0](https://github.com/Wilfred/difftastic/tree/0.72.0) · [bottom 0.16.1](https://github.com/ClementTsang/bottom/tree/0.16.1)

버전별 원본에 해당 배포본의 docs/overlay를 적용한 뒤 cargo build --release --locked를 실행합니다. Difftastic은 Janet과 LaTeX 소스 및 Janet 쿼리의 심볼릭 링크가 유지돼야 합니다. 이 빌드에서는 링크 대상을 직접 복사하고 CFLAGS와 CXXFLAGS의 -ffile-prefix-map 옵션으로 작업 경로를 치환했습니다. 생성된 exe와 예제 또는 설정 파일은 program 안에 넣습니다.

