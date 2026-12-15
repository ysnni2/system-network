# 아카이브와 유틸리티

학습 범위: Ch. 9, 11 · 복습용

아카이브는 여러 파일을 묶는 작업이고 압축은 저장 크기를 줄이는 작업입니다.

```bash
tar cvf backup.tar sample.txt
tar tvf backup.tar
gzip backup.tar
gunzip backup.tar.gz
```

| 도구 | 용도 |
| --- | --- |
| tar, jar | 아카이브 |
| gzip / gunzip | gz 압축 및 해제 |
| zip / unzip | zip 압축 및 해제 |
| bzip2 / bunzip2 | bz2 압축 및 해제 |
| wc | 행, 단어, 문자 수 |
| sort | 정렬 |
| uniq | 인접한 중복 행 제거 |
| cut | 필드 또는 문자 범위 추출 |
| split | 파일 분할 |
| paste | 파일의 행을 가로로 연결 |
| dd | 블록 단위 복사 |

## 로그 집계 복습 예시

```bash
printf 'INFO\nWARN\nINFO\nERROR\n' > sample.log
sort sample.log | uniq -c
wc -l sample.log
```

실제 서버 로그가 아닌 예시입니다. uniq는 인접한 중복만 처리하므로 먼저 정렬합니다.

[목차](../README.md)
