# 셸과 Bash

학습 범위: Ch. 12–13 · 복습용

셸의 주요 역할은 명령 해석, 스크립트 실행 및 사용자 환경 설정입니다. 수업에서는 Bourne Shell, Korn Shell, C Shell 및 Bash를 다뤘습니다.

| 문법 | 역할 |
| --- | --- |
| `name=value` | 변수 지정 |
| `export name` | 자식 프로세스 환경에 변수 전달 |
| `$1`, `$#` | 첫 인자, 인자 개수 |
| `$?` | 직전 명령 종료 상태 |
| `read` | 입력 받기 |
| `if`, `case` | 조건 분기 |
| `for`, `while`, `until` | 반복 |
| `bash -n`, `bash -x` | 구문 검사, 실행 추적 |

## 파일 존재 확인 예시

```bash
#!/usr/bin/env bash
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 FILE"
    exit 2
fi

if [ -f "$1" ]; then
    echo "File exists: $1"
else
    echo "File not found: $1"
    exit 1
fi
```

당시 과제 코드가 아니라 복습용으로 구성한 예시입니다.

[목차](../README.md)
