# 시스템 관리

학습 범위: Ch. 14 · Solaris 11과 Ubuntu 환경 구분

## 사용자 및 그룹

| 항목 | 역할 |
| --- | --- |
| /etc/passwd | 계정 정보 |
| /etc/shadow | 제한된 비밀번호 관련 정보 |
| /etc/group | 그룹 정보 |
| useradd, usermod, userdel | 사용자 관리 |
| groupadd, groupmod, groupdel | 그룹 관리 |
| su | 사용자 전환 |

root 권한은 필요한 작업에 한해 사용하고, 계정 삭제 전에는 영향 범위를 확인합니다.

## 서비스와 패키지

| 환경 | 서비스 관리 | 패키지 관리 |
| --- | --- | --- |
| Solaris 11 (교안) | svcs, svcadm | pkg |
| Ubuntu (추가 참고) | systemctl (systemd 환경) | apt |

Ubuntu 클라우드 과제에서는 apt update 및 apt install을 사용했습니다. systemctl은 환경별 차이를 이해하기 위한 추가 참고이며 당시 실행 기록은 아닙니다.

## 네트워크 관리

네트워크 인터페이스와 주소를 확인하고, 설정 변경 전 기존 상태를 확인하는 것이 중요합니다. 방화벽 및 가상화의 구체적인 실습 결과는 기록이 추가로 확보되면 정리할 예정입니다.

[목차](../README.md)
