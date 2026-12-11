# 개발 및 검증 가이드

## 환경과 원칙

주력 환경은 macOS ARM64와 CLion입니다. C++17 표준을 사용하며, `<bits/stdc++.h>` 및 VLA 같은 비표준 기능은 피합니다. 기존 Windows/MSYS2 UCRT64 GCC 환경의 활용도 가능합니다.

2026-12-11 초기 환경 확인 기록(필수 고정 버전이 아님):

| 구성 | 확인값 |
| --- | --- |
| Apple Clang | 21.0.0 |
| Target | arm64-apple-darwin27.0.0 |
| CLion 번들 LLDB | 21.1.7 |
| CLion 번들 CMake | 4.4.2 |
| 빌드 도구 | Ninja 자동 감지 |

컴파일러는 `clang++ --version`, `xcrun --find clang++`, `uname -m`으로 확인합니다.

## CLion 단일 파일 실행

CMake 프로젝트 없이 각 `main()`을 포함한 파일을 독립적으로 실행합니다. 실행 구성 유형은 C/C++ File이며 다음을 초기값으로 권장합니다.

- 컴파일러: 감지된 Apple Clang
- 컴파일러 옵션: `-std=c++17 -Wall -Wextra -Wpedantic`
- 작업 디렉터리: `$PROJECT_DIR$/build` (먼저 디렉터리 생성)
- 디버그 프로파일: LLDB

현재 로컬에서 작업 디렉터리를 변경한 뒤 `build/hello`가 생성된 것을 확인했습니다. 새 실행 구성에도 동일한 설정이 필요할 수 있으므로 구성 템플릿을 적용한 후 확인합니다. 작업 디렉터리는 프로그램의 상대경로 기준이기도 합니다. 같은 파일명(main.cpp, test.cpp 등)을 공유하는 실행 구성은 출력 충돌 가능성이 있으므로 필요하면 주제별 빌드 경로를 나눕니다.

## 터미널에서 직접 실행

저장소 루트에서 실행합니다. 아래는 기존 프로그래머스 테스트 파일을 활용한 예시이며, 다른 단일 파일을 실행할 때는 소스 경로와 결과물 이름을 바꿉니다.

```bash
mkdir -p build
clang++ -std=c++17 -Wall -Wextra -Wpedantic algorithms/programmers/lv0/120802/test.cpp -o build/programmers-120802
./build/programmers-120802
```

디버깅 시 `-g -O0`를 추가하여 소스 수준의 추적을 쉽게 할 수 있습니다. LLDB로 중단점, 변수, 호출 스택 및 메모리를 관찰합니다. 메모리 오류 검증이 필요하면 `-fsanitize=address,undefined` 등을 별도로 실험합니다.

Windows PowerShell에서 GCC가 PATH에 있을 때:

```powershell
New-Item -ItemType Directory -Force build
g++ -std=c++17 -Wall -Wextra -Wpedantic algorithms/programmers/lv0/120802/test.cpp -o build/programmers-120802.exe
./build/programmers-120802.exe
```

`.out`은 Unix 계열 실행 파일을 구분하기 위한 이름 관례이지 실행에 필요한 확장자가 아닙니다. `build/`는 이미 Git에서 제외되므로 해당 경로 안에서는 확장자 없는 macOS 실행 파일도 허용합니다. 기존 `*.out`, `*.exe`, `*.dSYM/` 제외 규칙도 유지합니다.

## 플랫폼별 문제 검증

백준 코드는 표준 입출력과 `main()`을 포함하는 독립 프로그램입니다. 로컬 예제 및 반례 확인 후 제출합니다. 로컬 통과만으로 채점 통과를 기록하지 않습니다.

프로그래머스의 기존 폴더는 `solution.cpp` (제출용 함수), `test.cpp` (로컬 실행), `README.md` (문제 정보와 상태)로 구성됩니다. 위의 터미널 실행 예시처럼 test.cpp만 컴파일합니다.

기존 테스트 규약은 종료 코드 0(예제 통과), 1(실패), 2(미구현)입니다. 기존 풀이와 테스트를 그대로 보존합니다. 문제 상태는 문제별 README에 기록하고, 실제 채점 통과 여부는 구분합니다.

## 형상 관리 및 확장

- 소스, 테스트, 문서, 필요한 공유 설정은 Git에서 관리합니다.
- `build/`, IDE별 로컬 설정(`.idea/`, `.vscode/`), 바이너리 및 디버깅 심볼은 기존 `.gitignore`를 적용합니다.
- `.clang-format` 및 `.gitattributes` 규칙을 유지합니다.
- `git status --short`, `git diff`, `git diff --cached`로 커밋할 내용을 확인합니다.
- 다중 파일 빌드, 반복 검증, 자동화가 실제로 필요할 때 CMake, 단위 테스트 도구, CI 등을 검토합니다. 초기에는 도입하지 않습니다.
