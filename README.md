![VMware Infra Lab · 밤의 서버실과 가상머신을 바라보는 고양이](./assets/banner.png)

# 물리 서버 한 대로 구축한 VMware 가상화 실습망

**정주연 · 정보통신공학과 · 교내 서버 가상화 교육**  
2026년 12월 18일, 21~24일 · 총 5일

Dell 물리 서버에 ESXi를 설치하고, 외부망과 분리한 가상 스위치에 Windows Server와 두 종류의 클라이언트를 연결했습니다. Windows 10과 Ubuntu가 DHCP로 주소를 받는 것을 확인한 뒤, 중첩 가상화 환경에 vCenter를 배포하고 템플릿에서 ESXi 세 대를 추가로 만들었습니다.

[구축 과정과 주소표](./docs/lab.md)　·　[장애 해결 6건](./docs/troubleshooting.md)　·　[검증 체크리스트](./docs/verification.md)

## IP를 받았는데도 왜 ping이 안 될까?

실습 중 같은 증상에 세 번 부딪혔습니다. 어느 장비에서 어디로 보냈는지를 구분하니 살펴볼 설정이 달라졌습니다.

| 출발지 → 목적지 | 확인한 단서 | 응답이 돌아온 시점 |
| --- | --- | --- |
| NAT 서버 ↔ DNS·DHCP 서버 | 두 VM의 내부망 연결 설정이 서로 달랐습니다. | [가상 어댑터의 연결망을 맞춘 뒤](./docs/troubleshooting.md#nic) |
| Windows Server → Windows 10 | 클라이언트가 이미 DHCP 주소를 받았습니다. | [수신 측 ICMP 규칙을 조정한 뒤](./docs/troubleshooting.md#icmp) |
| Windows 10 → Nested ESXi | DNS를 설정한 뒤에도 IP로 보낸 ping이 실패했습니다. | [상위 ESXi의 실습용 포트 그룹 정책을 바꾼 뒤](./docs/troubleshooting.md#nested) |

세 번째 사례에서 가장 유용했던 단서는 **DNS 설정 후에도 결과가 같았다는 사실**입니다. 목적지 IP를 직접 입력한 시험이어서 이름 조회와 별개로 가상 스위치까지 경로를 따라가 봤습니다.

## 네트워크 구성

[![외부 vSwitch0과 내부 vSwitch1을 두 개의 가상 NIC가 달린 RRAS 서버가 연결합니다. 내부망에는 AD·DNS·DHCP 서버, Windows 10, Ubuntu, Nested ESXi가 있습니다.](./assets/topology.svg)](./assets/topology.svg)

보라색 선은 외부망 연결, 민트색 선은 내부망 연결입니다. 노란 점선은 Windows 10에서 설치 프로그램을 실행해 Nested ESXi 안에 vCenter Server Appliance를 배포한 과정을 나타냅니다. 그림의 주소는 모두 문서용 예시입니다.

## 구축 결과

- **서버와 네트워크**　ESXi 관리망을 설정하고, 내부망 전용 가상 스위치를 만들었습니다. 두 망에 연결한 Windows Server에서 RRAS의 NAT 기능을 구성했습니다.
- **게스트와 서비스**　AD DS, DNS, DHCP를 구성했습니다. Windows 10과 Ubuntu에서 주소 할당을 확인하고, Windows에서 이름과 IP를 양방향으로 조회했습니다.
- **통합 관리**　vCenter에서 데이터센터와 클러스터를 만들고, Content Library에 등록한 OVA 템플릿으로 추가 호스트 세 대를 배포했습니다. 이번 실습에서는 HA, DRS, vSAN을 비활성화했습니다.

## 실습 원문

| 단계 | 티스토리 기록 |
| --- | --- |
| 물리 서버 준비 | [01 · ESXi 설치와 첫 Windows Server VM](https://jooyeonlog.tistory.com/31) |
| 내부망 서비스 | [02 · ESXi 네트워크와 DNS·DHCP](https://jooyeonlog.tistory.com/35) · [03 · RRAS와 NAT](https://jooyeonlog.tistory.com/36) · [04 · 서버 통신 장애 해결](https://jooyeonlog.tistory.com/37) |
| 중첩 가상화 | [05 · 게스트와 Nested ESXi](https://jooyeonlog.tistory.com/41) · [06 · vCenter와 템플릿 배포](https://jooyeonlog.tistory.com/42) · [07 · 중첩 환경 장애 해결](https://jooyeonlog.tistory.com/43) |

## 다음 실습에서 확인할 것

이번에는 설정을 바꾼 뒤 통신이 복구되는 지점까지 확인했습니다. 다음에는 같은 출발지와 목적지를 유지하고 정책을 하나씩 바꾸면서, 어느 조건에서 응답이 달라지는지 [점검표](./docs/verification.md)에 남기려고 합니다.

---

[Jooyeon's Lab](https://github.com/jooyeon1004)　·　[Engineering Blog](https://jooyeonlog.tistory.com/)
