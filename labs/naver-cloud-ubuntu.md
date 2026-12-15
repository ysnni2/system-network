# Naver Cloud Ubuntu 서버 구성

2025년 유닉스시스템 과제 · 2026년 12월 재정리

## 서버 생성과 접속

1. Ubuntu 이미지 선택
2. VPC 및 Subnet 확인
3. 새로운 공인 IP 할당
4. 초기 관리자 비밀번호 확인에 필요한 인증키 생성
5. 서버 생성 후 PuTTY로 공인 IP에 원격 접속

| 항목 | 역할 |
| --- | --- |
| VPC | 논리적으로 분리된 클라우드 네트워크 |
| Subnet | VPC 내부의 네트워크 구간 |
| Public IP | 외부 접속에 사용하는 주소 |
| PuTTY | SSH 원격 접속 도구 |

## 개발 환경 구성

### Java

과제에서 OpenJDK 11을 설치하고 vi로 소스 파일을 작성했습니다.

```bash
sudo apt install openjdk-11-jdk
vi test.java
```

복습용 컴파일·실행 예시 (클래스명이 Test인 경우):

```bash
javac Test.java
java Test
```

### Python

```bash
python3 --version
sudo apt update
sudo apt install python3
nano hello.py
```

과제에서 버전 확인, 패키지 설치 여부 확인 및 파일 작성을 진행했습니다. Python 프로그램의 최종 출력 화면은 확인되지 않습니다.

### C

```bash
gcc --version
nano hello.c
gcc hello.c -o hello
./hello
```

당시 과제 화면에서 C 프로그램의 출력 `hello C !!`를 확인할 수 있습니다.

## 기록 범위

당시 보고서를 바탕으로 정리한 내용이며 현재 서버를 재생성하거나 재접속한 것은 아닙니다. 인증키, 초기 비밀번호, 실제 IP 및 계정 정보는 공개하지 않습니다. 방화벽과 접근 제어의 세부 설정은 확인되지 않아 포함하지 않았습니다.

[목차](../README.md)
