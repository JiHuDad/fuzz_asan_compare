# libxml2 ASAN/UBSAN Fuzzing 가이드

## 개요
이 문서는 macOS 환경에서 Homebrew LLVM을 사용하여 AddressSanitizer (ASAN) 및 UndefinedBehaviorSanitizer (UBSAN)가 적용된 `libxml2` Fuzzing 환경을 구축하는 절차를 설명합니다.

## 진행 완료 단계

### 1. 환경 설정 (Environment Setup)
- GitLab에서 `libxml2` 소스 코드를 클론하였습니다.
- 필수 의존성 설치: `automake`, `libtool`, `llvm` (Homebrew 사용).
- **문제 해결**: Apple 기본 Clang은 `libFuzzer` 링킹을 지원하지 않는 문제가 있어, Homebrew로 설치한 LLVM (`/opt/homebrew/opt/llvm`)으로 컴파일러를 변경했습니다.

### 2. 컴파일 (Compilation)
- ASAN/UBSAN 및 커버리지 측정을 위한 `fuzzer-no-link` 옵션을 적용하여 설정했습니다.
- **주요 플래그**:
    - `CC=/opt/homebrew/opt/llvm/bin/clang`
    - `CFLAGS="-fsanitize=fuzzer-no-link,address,undefined ..."`
    - `LDFLAGS="-fsanitize=address,undefined -L/opt/homebrew/opt/llvm/lib ..."`
    - **수정사항**: macOS 링커 오류 해결을 위해 `-isysroot $(xcrun --show-sdk-path)` 옵션 추가.
- 라이브러리 빌드 성공.

### 3. Fuzzing 설정 (Fuzzing Setup)
- `fuzz/` 디렉토리 내의 내장 Fuzzer (`xml`) 및 시드 생성기 (`genSeed`) 빌드.
- `libxml2` 테스트 케이스를 기반으로 시드(Seed) 데이터 생성.

### 4. 실행 (Execution)
- `xml` Fuzzer 50,000회 실행.
- 실행 명령어:
  ```bash
  ./fuzz/xml -dict=fuzz/xml.dict -max_len=80000 -runs=50000 fuzz/corpus/xml fuzz/seed/xml
  ```

## 결과
- **성과**: 50,000번의 실행을 약 31초 만에 완료.
- **크래시**: Fuzzing 실행 중에는 크래시가 발견되지 않음.
- **추가 발견**: Fuzzing과는 별개로 표준 테스트 스위트(`make check`) 실행 중 `xmlVRaiseError`에서 Use-After-Free 크래시를 발견함.

## 향후 계획
- 실제 보안 취약점을 찾기 위해서는 장시간(수 시간~수 일) Fuzzer 구동 필요.
- `fuzz/` 디렉토리의 다른 타겟(`html`, `schema`, `xpath` 등)으로 범위 확장 권장.
