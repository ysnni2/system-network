# UNIX와 파일 시스템

학습 범위: Ch. 1–3 · 복습용 명령어 정리

커널은 프로세스, 메모리, 파일 시스템 및 장치를 관리하고, 셸은 사용자 명령을 해석하여 실행합니다.

| 명령 | 용도 |
| --- | --- |
| `pwd`, `cd` | 현재 경로 확인 및 이동 |
| `ls -la` | 숨김 파일 포함 상세 목록 |
| `mkdir`, `rmdir` | 디렉터리 생성 및 빈 디렉터리 삭제 |
| `cat`, `more`, `tail` | 파일 내용 확인 |
| `tail -f` | 파일에 추가되는 내용 확인 |
| `cp`, `mv`, `rm` | 복사, 이동, 삭제 |
| `ln`, `ln -s` | 하드 링크, 심볼릭 링크 |
| `touch` | 파일 생성 또는 시간 정보 변경 |
| `man` | 명령어 매뉴얼 확인 |

절대 경로는 루트 디렉터리 기준이고 상대 경로는 현재 작업 위치 기준입니다. 하드 링크는 같은 inode를 참조하지만 심볼릭 링크는 대상 경로를 가리킵니다.

## 복습 예시

```bash
mkdir unix-review
cd unix-review
touch sample.txt
cp sample.txt copy.txt
ln -s sample.txt shortcut.txt
ls -li
```

삭제 전에는 현재 경로와 대상 파일을 확인합니다. 위 예시는 복습용이며 당시 실행 기록은 아닙니다.

[목차](../README.md)
