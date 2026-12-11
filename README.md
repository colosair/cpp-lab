# cpp-lab

C++ 언어, 자료구조 및 알고리즘을 학습하고 직접 구현하며, 기술적 판단을 실험과 검증으로 발전시키는 개인 학습 저장소입니다.

## 목적

- C++의 언어적 특징과 내부 동작 원리 이해
- 알고리즘 문제 해결 및 코딩테스트 역량 강화
- 자료구조 직접 구현을 통한 메모리 구조와 연산 원리 이해
- 자료구조와 알고리즘의 장단점, 복잡도 및 트레이드오프 검증
- 개별 기술을 연결한 통합적인 CS 역량 확보

공통 언어 기초를 빠르게 복원한 후 알고리즘 문제 풀이와 자료구조 직접 구현을 **병렬로** 진행합니다. 학습 계획과 일정은 별도로 관리하며, 이 저장소에서는 구현 코드, 테스트, 실행 방법 및 검증 결과를 관리합니다.

## 학습 영역

| 영역 | 위치 | 목적 |
| --- | --- | --- |
| Language | [language/](language/) | 문법, STL 및 필요에 따른 Modern C++ 심화 |
| Algorithms | [algorithms/](algorithms/) | 문제 해결 및 코딩테스트 |
| Data Structures | [data-structures/](data-structures/) | 자료구조 직접 구현 및 검증 |
| Labs | [labs/](labs/) | 기술 실험 및 장기 확장 |

알고리즘은 [백준](algorithms/baekjoon/)을 주력으로 하며, 기존 [프로그래머스](algorithms/programmers/) 문제 및 테스트도 계속 활용할 수 있습니다. Spatial, Systems, Embedded, Robotics는 기존 관심 영역으로 보존하고 필요할 때 확장합니다.

## 개발 환경

- IDE: JetBrains CLion (주력)
- 표준: C++17
- 컴파일러: Apple Clang (macOS), GCC (기존 Windows 환경)
- 디버거: LLDB (macOS), GDB (기존 Windows 환경)
- 빌드: 단일 파일 직접 컴파일부터 시작하고, 필요에 따라 CMake 도입
- 빌드 결과물: `build/` 등 Git 제외 경로에 분리

세부 설정, 실행 및 검증 방법은 [개발 가이드](docs/development.md)를 참고합니다.

## 구현 및 검증 원칙

작은 단위에서 직접 구현하고 실제 문제를 마주하며 구조를 개선합니다. 기술의 필요성, 내부 동작, 대안 및 트레이드오프를 이해하고 가능한 경우 테스트, 디버깅 및 측정으로 검증합니다. 확인되지 않은 결과를 완료 상태로 기록하지 않습니다.

## 이전 커리큘럼

개편 이전의 프로그래머스 중심 학습 계획과 장기 확장 방향은 [보존 문서](docs/archive/README.md)와 [curriculum-v1 태그](https://github.com/colosair/cpp-lab/tree/curriculum-v1)에 남겨 두었습니다. 기존 구현 및 테스트 자산은 삭제하지 않았습니다.
