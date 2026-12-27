# 한국어 소스 패치 6종의 Windows 빌드 결과

2026-12-27 · Windows x64

HY-KO.exe는 공식 프로그램을 호출하는 한국어 실행기입니다. 아래 검사는 overlay의 번역 소스를 원본에 적용해 빌드한 별도 파일을 대상으로 했습니다. ZIP에는 이 검사용 실행 파일이 들어 있지 않습니다. 원본의 일부 문구만 변경되며 다른 버전에서의 동작은 확인하지 않았습니다.

## 검증 환경

Rust는 x86_64-pc-windows-gnu 대상, GlazeWM은 nightly, 나머지 Rust 프로그램은 1.101.0을 사용했습니다. RUSTFLAGS=-Clink-self-contained=yes와 경로 치환, 최적화 수준 1, LTO 끄기, codegen-units 16, 디버그 기호 제거를 적용했습니다. 실행 파일 해시는 이 환경에서 생성한 결과의 기록이며 배포 ZIP의 해시는 [SHA256SUMS.txt](SHA256SUMS.txt)에 있습니다.

## scrcpy 5.2

Windows x64에서 소스에 패치를 적용해 빌드했습니다. 새로 만든 scrcpy-ko.exe의 --help에서 ‘scrcpy 창을 항상 위에 표시합니다.’ 등 한국어 도움말을 확인했습니다. 휴대폰 연결과 화면 전송은 시험하지 않았습니다.

[한국어 자료 ZIP](scrcpy-5.2-HY-ko.zip)

~~~text
GCC 16.2.0, C11. app/meson.build의 Windows 클라이언트 소스 81개를 컴파일한 뒤 공식 v5.2 배포판의 SDL 3.4.22, libusb 1.0.30, FFmpeg 9.1 DLL에 연결했습니다. 한국어 도움말 31개를 모두 대조했습니다. Android 서버는 빌드 대상에서 제외했습니다.

실행 확인
scrcpy-ko.exe --version   [exit 0]
scrcpy-ko.exe --help   [exit 0]

검증 파일 SHA-256
6cf7b09405f4575928d5bf89e04c7464b9fd422343f14eb9e1c9c034da26b345  scrcpy-ko.exe

소스 패치 SHA-256
1cc24dfa878e733b69abbd14cc26a04f681b1ed2f238eef802cc9dd8391bcc5c  overlay/app/src/cli.c
~~~

## Espanso 2.4.1

Windows x64에서 검색창·입력 폼용 선택 모듈(Modulo)을 제외하고 빌드했습니다. 별도 설정 폴더에서 match list를 실행해 한국어 예문 3개를 확인했습니다. 공식 v2.4.1 소스의 내부 버전은 2.4.0이어서 --version에도 2.4.0으로 표시됩니다.

[한국어 자료 ZIP](Espanso-2.4.1-HY-ko.zip)

~~~text
cargo rustc --release --locked -p espanso --bin espanso --no-default-features --features native-tls -- -L native=<GDI+ 가져오기 라이브러리 폴더>
Windows의 gdiplus.dll에서 gendef와 dlltool로 만든 libgdiplus.a만 별도 폴더에 두었습니다. 메뉴와 명령 17곳에 쓰인 한국어 표현 15개를 실행 파일에서 확인했습니다.

실행 확인
espanso.exe --version   [exit 0]
espanso.exe match list   [exit 0]

검증 파일 SHA-256
91f4207e02dbb07085329fe6c507595c5bd088a8f2e661f61f388c5591aea79c  espanso.exe

소스 패치 SHA-256
dfdff9b1cd3e72ef98974785d01493213e35051cc0604451db463ee8424a75e2  overlay/espanso-engine/src/process/middleware/context_menu.rs
431df850073236d05880d96d97f78a7e1ac4c16f8024ee07ac2adbb45dc363e0  overlay/espanso/src/cli/worker/builtin/debug.rs
eaf1a8fc02c1f15f7e50bf9a676890891beff976a58f2487634e49c22ff96d9e  overlay/espanso/src/cli/worker/builtin/process.rs
295a652d558799d4e4e095ca2ce73e1c2d10f2b278bb39a710cae3a667fc50bc  overlay/espanso/src/cli/worker/builtin/search.rs
~~~

## GlazeWM 3.10.1

Windows x64에서 빌드한 파일에 ‘설정 다시 읽기’, ‘창 애니메이션’ 등 트레이 메뉴 5개가 모두 들어간 것을 확인했습니다. 버전과 도움말 명령만 실행했습니다. 기존 창 배치에 영향을 주는 창 관리 기능과 트레이 메뉴 조작은 시험하지 않았습니다.

[한국어 자료 ZIP](GlazeWM-3.10.1-HY-ko.zip)

~~~text
cargo +nightly build --release --locked -p wm --bin glazewm
Rust nightly 2026-12-27, VERSION_NUMBER=3.10.1. 일반 권한 설정으로 빌드했습니다.

실행 확인
glazewm.exe --version   [exit 0]
glazewm.exe --help   [exit 0]

검증 파일 SHA-256
ac8f0514e4efbeef61c543960c10e17616653f7671137a6f48f37bc013d4f601  glazewm.exe

소스 패치 SHA-256
c3a748d3951c2a6242f1b5a61bf7593239e124911df9a1835a4df6d31bc057d8  overlay/packages/wm/src/sys_tray.rs
~~~

## pastel 0.12.0

Windows x64에서 새로 빌드한 pastel의 --help에 ‘화면에서 색상 추출’ 등 한국어 설명이 표시됩니다. 실제로 pastel format hex "#117d80"을 실행해 #117d80이 출력되는 것도 확인했습니다.

[한국어 자료 ZIP](pastel-0.12.0-HY-ko.zip)

~~~text
cargo build --release --locked
도움말에서 번역한 22개 명령 설명을 모두 대조했습니다.

실행 확인
pastel.exe --version   [exit 0]
pastel.exe --help   [exit 0]
pastel.exe format hex #117d80   [exit 0]

검증 파일 SHA-256
744f17266bc62e526f30258bd6d61055f61e8afaf2a109483230c7e10fa8bb9b  pastel.exe

소스 패치 SHA-256
081a24cfbf0232b9bfa17d7c72ad569c5595e9636064a8c869c54dff16a0584f  overlay/src/cli/cli.rs
~~~

## Difftastic 0.72.0

Windows x64에서 직접 빌드해 JSON 파일을 비교했습니다. 내용이 같을 때는 ‘변경 사항이 없습니다.’, 공백만 바꿨을 때는 ‘문법 구조에 바뀐 부분이 없습니다.’가 나왔습니다. 숫자를 바꾸면 두 값이 나란히 표시됩니다.

[한국어 자료 ZIP](Difftastic-0.72.0-HY-ko.zip)

~~~text
cargo build --release --locked
원본 ZIP에서 심볼릭 링크가 비어 있으면 vendored_parsers 아래 Janet 및 LaTeX 문법 파일과 Janet의 highlights 쿼리를 링크 대상 파일로 복원해야 합니다. 도움말 3개와 JSON 비교 결과를 확인했습니다.

실행 확인
difft.exe --version   [exit 0]
difft.exe --help   [exit 0]
difft.exe --color never 0.json 0.json   [exit 0]
difft.exe --color never 0.json 1.json   [exit 0]
difft.exe --color never 0.json 2.json   [exit 0]

검증 파일 SHA-256
9ba396590f8155264a6b066a2e63bc0f72e33071fda3b64984d5b20d40eacb71  difft.exe

소스 패치 SHA-256
2b2e919cd4e641178a512f3380a1a8ddeb5361fe41efc8123dccd4eb6f8db8e4  overlay/src/main.rs
f203675b31b9aedce8f97a24f059bf058fda647c24229c70ec25640bdf2ac5a6  overlay/src/options.rs
~~~

## bottom 0.16.1

Windows x64에서 빌드한 btm을 실제 터미널에서 실행했습니다. ‘프로세스’, ‘메모리’, ‘디스크’, ‘온도’, ‘네트워크’가 한글로 표시됐습니다. ? 키로 ‘도움말’을 열고 Esc 키로 닫는 동작도 확인했습니다.

[한국어 자료 ZIP](bottom-0.16.1-HY-ko.zip)

~~~text
cargo build --release --locked
160열 × 45행의 격리된 Windows 터미널에서 별도 설정 파일을 사용했습니다. 모니터에 표시된 프로세스명과 수치는 저장하지 않았습니다.

실행 확인
btm.exe --version   [exit 0]
btm.exe --help   [exit 0]

검증 파일 SHA-256
8ce320f27a13679eda218d66d68a0aa2d53f184fca7795de90f32e74c857848c  btm.exe

소스 패치 SHA-256
a79031cfb55a61cdf06c89e727923779a31f7378c8f5a2a7a51192925d37a78c  overlay/src/canvas/components/time_series/base.rs
71cd1aed7717e16704f152f1f72882b2e6a029f65d007cb517c1f75f382bf235  overlay/src/canvas/dialogs/command_dialog.rs
d98b756c013fdbce52fbcd0a03c6519c328cef49bb00590ee5e078ddc8b65ad6  overlay/src/canvas/dialogs/help_dialog.rs
c0f6daa35543fc273bd48399eace1081a2beb4a5c7d044688baaf615fa276a33  overlay/src/canvas/dialogs/process_kill_dialog.rs
3a9e4b1b795c93697de5120ea6754cc6faf119ee9a7822f9e3ac31130d35fb66  overlay/src/canvas/widgets/battery_display.rs
ea66924e378479b7dd5a347c9d79acb1e72ace516cc3489218afab2b37f6fa74  overlay/src/canvas/widgets/mem_graph.rs
613db709a70512a957ebdfe87214f904177558f8691d5fa2a4f7ff7215034bd4  overlay/src/canvas/widgets/network_graph.rs
4ca2de18a161bb2f23ec16c7ce16ed3f3c409a5028476c4d312813a2f0f1dc2f  overlay/src/canvas/widgets/process_table.rs
db914c8cf08de1664a811a1d94736617cd6be1fd4b56e26d17c16afa510efbab  overlay/src/widgets/disk_table.rs
68965176c5b351f3c1be980543159b7a18246ee9bf11478a9505529abd6af1df  overlay/src/widgets/process_table.rs
1e1e3cf575b2e267b6107ae5ba3aa4e461708a00509f0c1bbc64c32081842201  overlay/src/widgets/temperature_table.rs
~~~
