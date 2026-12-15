# System & Network

2025년 유닉스시스템 수업에서 공부한 내용과 클라우드 서버 실습을 정리한 저장소입니다. 당시 과제와 강의 내용을 바탕으로 2026년 12월에 다시 정리했습니다.

## Cloud Lab

네이버 클라우드에서 Ubuntu 서버를 생성하고 PuTTY로 원격 접속한 실습입니다. VPC와 Subnet을 확인하고 공인 IP를 할당했으며, 접속 후 Java, Python, C 개발 환경을 구성했습니다.

| 환경 | 사용 기술 |
| --- | --- |
| Cloud | Naver Cloud Platform |
| OS | Ubuntu |
| Network | VPC, Subnet, Public IP |
| Remote access | PuTTY, SSH |
| Development | OpenJDK, Python 3, GCC |

[클라우드 서버 실습 기록 →](labs/naver-cloud-ubuntu.md)

## Study Notes

| 주제 | 주요 내용 |
| --- | --- |
| [01. UNIX와 파일 시스템](notes/01-unix-files.md) | 커널과 셸, 경로, 파일 및 디렉터리 |
| [02. 아카이브와 유틸리티](notes/02-archive-utilities.md) | tar, 압축, sort, uniq, cut |
| [03. 네트워크와 통신](notes/03-network.md) | 원격 접속, 호스트 확인, 파일 전송 |
| [04. 셸과 Bash](notes/04-shell.md) | 환경변수, 조건문, 반복문, 디버깅 |
| [05. 시스템 관리](notes/05-system-administration.md) | 계정·그룹, 서비스, 패키지, 네트워크 |

---

## 기록 범위

클라우드 실습은 당시 제출한 과제 보고서를 바탕으로 정리했습니다. 학습 노트의 명령어와 코드는 복습용 예시이며, 모두 직접 실행했다는 의미는 아닙니다. 강의자료는 Solaris 11 중심, 클라우드 실습은 Ubuntu 환경이므로 환경별 명령을 구분했습니다.

VMware, PowerShell 및 방화벽 실습은 세부 기록을 확인한 후 별도로 정리할 예정입니다.

**참고 자료** · 윤소정·이종원, 『유닉스 이론과 실습(3판)』, 한빛아카데미, Ch. 1–3, 9–14. 교안 원본 및 개인 식별 정보가 포함된 과제 원본은 공개하지 않습니다.
