# 🏗️ (주)먼작귀몰 IT 인프라 구축 프로젝트

> 가상 기업의 쇼핑몰·사내 업무 인프라를 **설계부터 구축, 보안 점검, 장애 대응, 교차 검증, 문서화까지** 실무 흐름대로 수행한 6인 팀 프로젝트
> **담당: 네트워크·IP 설계** · Wireshark 통신 검증 · HTTPS 적용(도전 과제)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.11.17 ~ 2026.12.01 (10일 · 80시간) |
| 인원 | 6명 (PM·문서 / 네트워크·IP / Windows Server / Linux / 컨테이너·Kubernetes / 점검·로그) |
| 과정 | 이스트캠프 가디언즈 인프라보안 15기 · 1차 팀 프로젝트 |
| 환경 | 개인 PC별 VMware Workstation 가상 환경 (비대면, 각자 구축 후 팀 문서로 통합) |
| 결과 | 6명 전원 서버(S1-S6)·컨테이너(C1-C5) 인증 완료 · 기본 보안 점검 7개 항목(팀 기준 5 + 작업 지시서 기타 2) 적용 전후 비교 · 장애 일지 28건 · 다른 3개 팀과 매뉴얼 상호 교차 검증, 받은 의견 11건 반영(2건은 부분 반영) |
| 산출물 | 프로젝트 계획서 · 통합 구축 매뉴얼 · 담당 분야 가이드 · 장애 일지 · 최종 보고서 |

<img width="1003" height="566" alt="image" src="https://github.com/user-attachments/assets/16ed0f8e-978e-4d27-8ffc-27f59bc7ad84" />

<img width="1006" height="565" alt="image" src="https://github.com/user-attachments/assets/7dcd75c9-cd51-44ca-ab6a-1fdce6c6cffe" />

---

## 📌 목차
1. [프로젝트 배경](#-프로젝트-배경)
2. [기술 스택](#-기술-스택)
3. [인프라 구성도](#-인프라-구성도)
4. [내 역할 — 네트워크·IP 담당](#-내-역할--네트워크ip-담당)
5. [구축 결과](#-구축-결과)
6. [트러블슈팅](#-트러블슈팅)
7. [배운 점 — 이론에서 실무로](#-배운-점--이론에서-실무로)
8. [회고와 다음 단계](#-회고와-다음-단계)
9. [저장소 구조](#-저장소-구조)

---

## 🎯 프로젝트 배경

외부 호스팅에 의존하던 온라인 쇼핑몰 기업(가상)이 잦은 접속 장애로 **자체 인프라 구축**을 의뢰한 시나리오입니다.

- 쇼핑몰 웹 서버와 사내 업무 서버를 새로 구축하고, **접속이 몰릴 때 서버를 쉽게 늘릴 수 있을 것**
- 고객사 직원이 **직접 운영할 수 있도록 문서를 꼼꼼하게** 남길 것

팀원 모두가 Linux 서버·기본 보안·Docker를 **각자 자기 PC에 직접 구축**했고, 분야별 담당자가 심화 구축과 팀 표준 가이드를 맡았습니다.

---

## 🧰 기술 스택

| 분류 | 사용 기술 |
|---|---|
| 가상화 | VMware Workstation (VMnet8 NAT) |
| Linux | Ubuntu 24.04.5 LTS, nginx 1.24.0, ufw, OpenSSH (ed25519 키 인증), netplan |
| Windows | Windows Server, IIS, NTFS 권한, PowerShell, 이벤트 뷰어 |
| 컨테이너 | Docker (비root 이미지, 볼륨, 환경 변수) |
| Kubernetes | k3d v5.9.0 (k3s v1.35.5) · kubeadm · Vagrant(libvirt/KVM) |
| 네트워크 분석 | Wireshark, Npcap |
| 보안 | 자체 서명 TLS 인증서, nginx 리버스 프록시 |

---

## 🗺️ 인프라 구성도

모든 팀원이 **같은 주소 체계**를 각자 PC에 만들어, 누구의 화면을 보더라도 `web01`은 항상 `192.168.100.10`이 되도록 설계했습니다.

| 서버 | 호스트명 규칙 | OS | IP | 역할 |
|---|---|---|---|---|
| web01 | `mjg-이름-web` | Ubuntu 24.04.5 LTS | 192.168.100.10 | 쇼핑몰 웹 서버 (nginx) |
| win01 | `mjg-이름-win` | Windows Server | 192.168.100.20 | 사내 업무 서버 (IIS, 사용자·그룹) |
| dock01 | `mjg-이름-dock` | Ubuntu 24.04 | 192.168.100.30 | Docker 호스트 + Kubernetes(k3d) |

팀원별 PC 사양(중첩 가상화 가능 여부, 메모리)이 달라 Kubernetes를 **세 가지 방식**으로 구성했고, 팀 최종안은 **k3d**입니다.

### C. k3d (팀 최종안 · dock01 위 컨테이너 노드)
![k3d 구성도](docs/architecture/C_k3d.png)

### A. Vagrant (중첩 가상화 가능 환경)
![Vagrant 구성도](docs/architecture/A_vagrant.png)

### B. VMware VM 3대 + kubeadm (중첩 가상화 불가 환경)
![k8s 단독 구성도](docs/architecture/B_standalone.png)

| 방식 | 노드 | 외부 접속 | 선택 기준 |
|---|---|---|---|
| C. k3d | Docker 컨테이너 3개 (server 1 + agent 2) | dock01:30080 | VM 한 대로 가볍게, 중첩 가상화 불필요 |
| A. Vagrant | libvirt/KVM VM 3대 (192.168.56.0/24) | dock01:30081 → socat → worker NodePort | 중첩 가상화 가능 + 메모리 여유 |
| B. kubeadm | VMware VM 3대 (192.168.100.40~42) | master:30080 (NodePort) | 중첩 가상화 불가 + VM 3대 실행 자원 |

---

## 🌐 내 역할 — 네트워크·IP 담당

### 1) 구성도와 IP·포트 계획 (REQ-01)

**공통 네트워크**
| 항목 | 값 | 비고 |
|---|---|---|
| 서버망 | 192.168.100.0/24 | VMware NAT (VMnet8) |
| 게이트웨이 | 192.168.100.2 | VMware NAT 게이트웨이 |
| 고정 IP | .10 / .20 / .30 (+ kubeadm 노드 .40~.42) | DHCP 범위(.128~.254)와 겹치지 않게 배치 |
| 내부 전용 대역 | 10.42/10.43 (k3s) · 10.244/10.96 (kubeadm) · 192.168.56.0/24 (Vagrant) | Pod·Service·노드 사설망 |

**포트 정책 (최종 상태)**
| 포트 | 서비스 | 서버 | 비고 |
|---|---|---|---|
| 22 | SSH | web01, dock01 | 키 인증만 허용, root 로그인 차단 |
| 80 | 웹 (nginx / IIS) | web01, win01 | |
| 443 | HTTPS | web01 | 도전 과제로 적용 (아래 3번) |
| 3389 | RDP | win01 | NLA 사용 |
| 8080 / 8081 | Docker 웹 컨테이너 | dock01 | 8081 → 비root 컨테이너(내부 8080), 8080 → 비교용 기존 컨테이너 |
| 30080 | Kubernetes NodePort | dock01 | |

**가상 네트워크 방식 선택: NAT**
| 방식 | 장점 | 단점 | 선택 |
|---|---|---|---|
| NAT | 보안성이 높고 IP 충돌이 없음 | 외부에서 들어오는 포트 포워딩이 번거로움 | ✅ |
| Host-Only | VM 간 내부 통신이 안정적 | 인터넷 접속 불가 (패키지 설치 불가) | |
| Bridge | VM이 외부와 바로 통신 | 실제 공유기 네트워크에 노출 | |

→ 패키지 설치를 위해 외부 통신은 필요하지만, 웹 서버를 실제 네트워크에 직접 노출하지 않으려고 **NAT**를 선택했습니다.

### 2) 구성도·문서 정합성 관리
- **구성도 작성**: 전체 시스템 구성도, 서버망 구성도, Kubernetes 3가지 방식(k3d·Vagrant·kubeadm) 구성도
- **교차 검증 의견 반영**: 다른 팀이 지적한 "구성도와 실제 호스트명 차이", "IP·포트 정리표 부재", "VM 설치 전 네트워크 설정 순서 문제"를 반영해 구성도 표기를 `web01(mjg-이름-web)` 형식으로 통일하고, IP·포트 표를 새로 만들고, 네트워크 설정 안내를 VM 설치 절차 안으로 옮김
- **통합 매뉴얼 네트워크 항목 검토**: 매뉴얼 전체를 읽고 포트·DNS 표기 불일치, netplan YAML 들여쓰기 오류, 구성도와 실제 명령어의 차이를 찾아 수정을 요청

### 3) HTTPS 적용 (도전 과제)
- web01(`mjg-ks-web`)에 **유효기간 1년 자체 서명 TLS 인증서**를 적용해 외부 요청을 443으로 받음
- web01의 nginx가 **TLS를 해제(리버스 프록시)** 하고 내부의 dock01:30080(Kubernetes NodePort)으로 전달

```
[호스트 PC 브라우저] --HTTPS(443)--> [web01 nginx: TLS 종료] --HTTP--> [dock01:30080 NodePort] --> Pod
        └──────── 암호화 구간 ────────┘                    └──────── 평문 구간 ────────┘
```

| nginx 설정 (443 수신 → dock01:30080 전달) | 자체 서명 인증서 (CN=web01, 1년) |
|---|---|
| ![nginx 설정](images/https/nginx_https_proxy_conf.png) | ![인증서](images/https/tls_cert.png) |

![브라우저 HTTPS 접속](images/https/browser_https.png)
자체 서명 인증서라 브라우저는 "주의 요함"으로 표시하지만, 통신 자체는 TLS로 암호화됩니다. 실제 서비스라면 공인 인증기관(CA)이 발급한 인증서가 필요합니다. 설정 발췌는 [`https/`](https/) 폴더에 있습니다.

### 4) Wireshark 통신 검증 (통합 매뉴얼 11장 가이드 작성)
호스트 PC에서 **VMnet8 어댑터**를 캡처해 VM 내부, VM과 호스트 사이의 통신을 확인했습니다. 캡처 전에 `arp -d *`로 ARP 캐시를 비워서 MAC 주소 교환이 새로 일어나게 했습니다.

| 확인 항목 | 필터 | 확인 내용 |
|---|---|---|
| IP와 MAC 응답 | `arp` | "192.168.100.10의 MAC은 누구?" → 응답으로 MAC 주소를 알려 주는 과정 |
| nginx / IIS 웹 | `ip.addr==192.168.100.10 && http` | HTTP 스트림을 열면 쇼핑몰·사내 공지 페이지 내용이 평문으로 그대로 보임 |
| Docker 컨테이너 | `tcp.port==8080` | 컨테이너가 켜져 있으면 SYN·ACK 교환, 꺼져 있으면 RST가 돌아오기도 함 |
| k8s NodePort | `tcp.port==30080 && http` | NodePort로 정상 연결 |
| SSH 키 인증 | `ip.addr==192.168.100.10 && ssh` | `Key Exchange Init` 이후 `Encrypted packet`으로 암호화 통신 |
| 방화벽 차단 | `tcp.port==3256` | 허용하지 않은 포트로 SYN을 보내면 응답 없이 **TCP Retransmission**만 반복 (DROP) |
| 게이트웨이 경유 | `ip.addr==192.168.100.10 && (dns \|\| icmp)` | 외부로 나가는 패킷의 목적지 MAC이 게이트웨이(.2)의 MAC과 같음 |

**HTTP vs HTTPS 비교 (Kubernetes 기준)**
| 비교 | HTTP (호스트 → dock01:30080) | HTTPS (호스트 → web01:443) |
|---|---|---|
| 프로토콜 | TCP + HTTP | TCP + TLS |
| 연결 과정 | 3-way handshake 후 바로 `GET` | 3-way handshake → Client Hello → Server Hello·인증서 → Change Cipher Spec → 암호화된 Application Data |
| 스트림 내용 | index.html이 그대로 보임 | 알아볼 수 없는 문자로 암호화 |
| 프록시 뒤 내부 구간 | - | web01에서 TLS가 풀린 뒤 dock01로 가는 구간은 **평문 HTTP**로 보임 |

**외부 구간 — 호스트(192.168.100.1) ↔ web01:443: TLS 핸드셰이크 후 암호화**
![TLS 핸드셰이크](images/https/ws_tls_handshake.png)

| 외부 구간 TCP 스트림: 암호화 | 내부 구간 HTTP 스트림: 평문 |
|---|---|
| ![HTTPS 암호화 스트림](images/https/ws_https_encrypted.png) | ![내부 평문 스트림](images/https/ws_inner_plaintext.png) |

**내부 구간 — web01(.10) → dock01(.30):30080: TLS 없이 바로 HTTP GET**
![내부 HTTP](images/https/ws_inner_http.png)

**비교용 — 호스트에서 dock01:30080으로 HTTP 직접 접속**
![HTTP 직접 접속](images/ws_http_direct.png)

---

## 🧱 구축 결과

| 영역 | 구현 내용 | 검증 |
|---|---|---|
| **Linux (web01)** | 고정 IP(netplan), 일반 계정 + sudo, SSH ed25519 키 인증, ufw(22·80·443), nginx 쇼핑몰 첫 화면 | `hostnamectl`, `ip addr`, `id`, `ufw status`, `ss -tln`, `curl -I` → 200, access.log·journalctl에서 내 접속 기록 확인 |
| **Windows Server (win01)** | 부서별 그룹(영업·물류·IT)과 NTFS 권한 분리, IIS 사내 공지, RDP, PowerShell 서비스 관리 | 다른 부서 계정 접근 차단 시험, 이벤트 ID 4624/4625 |
| **Docker (dock01)** | Dockerfile, 비root 이미지(uid=101 nginx), 포트 매핑, 볼륨, 환경 변수, 로그·재시작 | `docker ps`, `docker exec ... id`, 컨테이너 재생성 후 내용 유지 |
| **Kubernetes (k3d)** | Deployment(복제본 2개), NodePort 30080, ConfigMap, scale, 롤링 업데이트(1.0 → 2.0)와 롤백, Pod 삭제 후 자동 복구 | `kubectl get`, `rollout status`, `rollout undo`, 브라우저 접속 |

**기본 보안 점검 (팀 기준 5개 + 작업 지시서 기타 2개 = 7개 항목, 모두 적용 전 취약 → 적용 후 양호)**

| 번호 | 항목 | 적용 내용 |
|---|---|---|
| 1 | SSH root 로그인 차단 | `permitrootlogin no`, 비밀번호 인증 끄기, `sshd -T`로 실제 적용 값 확인 |
| 2 | 방화벽 최소 포트 | ufw 활성화, 22/80/443만 허용 |
| 3 | 웹 서버 버전 정보 노출 차단 | `Server: nginx/1.24.0 (Ubuntu)` → `Server: nginx` |
| 4 | 디렉터리 리스팅 비활성화 | `autoindex off` → 403 |
| 5 | 설정·웹 문서 권한 제한 | nginx.conf 644, 웹 루트 root 소유 755, 불필요 파일 삭제 |
| 6 | 불필요 서비스 중지·업데이트 | multipathd 비활성화, 단계적 배포(phased update)로 보류된 패키지까지 업데이트 |
| 7 | 컨테이너 비root 실행 | Dockerfile `USER` 지정, uid=0 → uid=101 |

### 📸 본인 구축 증빙 (web01 `mjg-ks-web` · dock01 `mjg-ks-doc`)
모든 캡처는 프로젝트 기간에 본인 PC의 VM에서 찍은 화면이며, 프롬프트에 호스트명이 보입니다.

<details>
<summary><b>서버 S1~S5 — 호스트명·IP, 계정, SSH 키 인증, 웹, 방화벽, 로그</b></summary>

| 항목 | 캡처 |
|---|---|
| S1 호스트명 (`hostnamectl`) | ![S1](images/server/S1_hostnamectl.png) |
| S1 고정 IP (`ip addr`) | ![S1](images/server/S1_ip_addr.png) |
| S2 관리 계정과 sudo (`id`) | ![S2](images/server/S2_id.png) |
| S2 SSH 키 인증 접속 | ![S2](images/server/S2_ssh_key_login.png) |
| S3 웹 서비스 (`curl -I`) | ![S3](images/server/S3_curl.png) |
| S4 방화벽 (`ufw status verbose`) | ![S4](images/server/S4_ufw.png) |
| S4 열린 포트 (`ss -tln`) | ![S4](images/server/S4_ss.png) |
| S5 nginx 접근 로그 | ![S5](images/server/S5_access_log.png) |
| S5 서비스 로그 (`journalctl -u nginx`) | ![S5](images/server/S5_journalctl.png) |

</details>

<details>
<summary><b>보안 설정 S6 — 적용 전후 비교 7개 항목</b></summary>

| 항목 | 캡처 |
|---|---|
| 1. root SSH 로그인 차단 | ![S6-1](images/server/S6-1_root_ssh_block.png) |
| 2. 방화벽 활성화와 최소 포트 | ![S6-2](images/server/S6-2_ufw.png) |
| 3. 버전 정보 노출 차단 (`nginx/1.24.0` → `nginx`) | ![S6-3](images/server/S6-3_banner.png) |
| 4. 디렉터리 리스팅 차단 (목록 노출 → 403) | ![S6-4](images/server/S6-4_autoindex.png) |
| 5. 설정 파일·웹 문서 권한 | ![S6-5](images/server/S6-5_permissions.png) |
| 6. 불필요 서비스 중지·업데이트 | ![S6-6](images/server/S6-6_services_update.png) |
| 7. 컨테이너 비root 실행 (uid=0 → docuser) | ![S6-7](images/server/S6-7_container_nonroot.png) |

</details>

<details>
<summary><b>컨테이너 C1~C5 — 이미지 빌드, 포트 매핑, 볼륨·환경 변수, 운영, 비root</b></summary>

| 항목 | 캡처 |
|---|---|
| C1 이미지 빌드 (`docker images`) | ![C1](images/container/C1_docker_images.png) |
| C2 포트 매핑 실행 (`docker ps`) | ![C2](images/container/C2_docker_ps.png) |
| C3 볼륨 연결 | ![C3](images/container/C3_volume.png) |
| C3 환경 변수 (`docker inspect`) | ![C3](images/container/C3_env.png) |
| C4 로그 확인, 중지·재시작 | ![C4](images/container/C4_logs_restart.png) |
| C5 비root 사용자 실행 | ![C5](images/container/C5_nonroot.png) |

Dockerfile 원본: [`docker/Dockerfile`](docker/Dockerfile) — `nginx:alpine` 기반, `docuser` 생성 후 `USER docuser`, 비root라 1024 미만 포트를 못 열어 내부 포트를 8080으로 변경

</details>

---

## 🔥 트러블슈팅

> 본인 장애 일지 5건 + 장애 대응 훈련 기록. 형식: **증상 → 확인한 내용 → 원인 → 해결 → 배운 점**

### 1. kubeadm init 실패, API 서버(6443) 연결 거부 — 팀 대표 장애 일지 선정
- **증상**: Kubernetes 마스터(192.168.100.40) 초기화 후 `dial tcp 192.168.100.40:6443: connect: connection refused`
- **확인**: 스크롤을 올려 앞 단계부터 다시 보니 `kubeadm init --apiserver-advertise-address=192.168.100.40 --pod-network-cidr=10.244.0.0/16` 결과에 이미 에러가 있었음 → 재실행하니 swap 관련 오류 → `free -h`로 끈 줄 알았던 swap이 여전히 할당된 것 확인
- **원인**: 검색해서 쓴 swap 비활성화 명령이 "특정 문자열이 있는 줄만 주석 처리"하는 방식이었는데, Ubuntu 24.04의 `/etc/fstab`에 있는 `/swap.img` 줄은 그 문자열과 일치하지 않아 주석 처리가 빠짐
- **해결**: `/etc/fstab`을 직접 열어 `/swap.img` 줄을 주석 처리하고 swap을 끈 뒤 재실행
- **배운 점**: 초기 설정 파일은 한 줄 치환 명령에 맡기지 말고 **직접 열어서 확인하고 고쳐야** 안전하다

<details>
<summary>캡처 보기 — <code>/etc/fstab</code> 수정 전후</summary>

| 수정 전: `/swap.img` 줄이 살아 있음 | 수정 후: `#/swap.img`로 주석 처리 |
|---|---|
| ![fstab 수정 전](images/troubleshooting/F02_fstab_before.png) | ![fstab 수정 후](images/troubleshooting/F02_fstab_after.png) |

</details>

### 2. Vagrant 클러스터의 노드·Pod 조회 불가 — kubelet 재시작 반복
- **증상**: 한동안 다른 작업을 하다 돌아와 `kubectl get pods`, `kubectl get nodes`를 실행하니 API 서버 관련 에러
- **확인**: `vagrant status`로 VM이 켜져 있는 것은 확인 → Kubernetes 쪽 문제로 범위를 좁힘 → `systemctl status kubelet`에서 켜졌다 꺼지기를 반복 → swap 할당 확인
- **원인**: 처음 swap을 끌 때 swap 파일 삭제와 "재부팅 후에도 꺼져 있게 하는" 설정을 함께 했지만, 명령 오류로 영구 설정이 제대로 적용되지 않아 **재부팅 후 마스터에서 swap이 다시 켜짐**. 게다가 워커 노드에는 이 설정을 아예 하지 않았음
- **해결**: 마스터와 워커 **모든 노드**의 `/etc/fstab` swap 줄을 직접 열어 주석 처리
- **배운 점**: 설정을 바꿀 때는 **관련된 모든 서버에 같은 설정을 맞춰야** 한다. 이번에는 팀원(점검·로그 담당, PM)과 함께 논의해서 해결했는데, 같이 풀어낸 경험이 혼자 답을 찾았을 때보다 훨씬 값졌다

<details>
<summary>캡처 보기 — API 서버 연결 거부 → kubelet 재시작 반복 → swap 원인 → 모든 노드 swap 해제 → Ready</summary>

**① API 서버(192.168.56.40:6443) 연결 거부**
![API 서버 연결 거부](images/troubleshooting/F04_api_refused.png)

**② kubelet이 `activating (auto-restart)` 상태, 종료 코드 1(FAILURE)**
![kubelet 상태](images/troubleshooting/F04_kubelet_status.png)

**③ `Restart=always`, 10초마다 재시작하며 재시작 횟수(NRestarts)가 681 → 683으로 계속 증가**
![kubelet 재시작 횟수](images/troubleshooting/F04_kubelet_nrestarts.png)

**④ 원인: 재부팅 후 마스터에 swap이 다시 2.9Gi 잡혀 있음 (수정 전 상태)**
![swap 활성](images/troubleshooting/F04_swap_on.png)

**⑤ 해결: 마스터·워커 3대 모두 swap 0B**
![모든 노드 swap 꺼짐](images/troubleshooting/F04_swap_off_all_nodes.png)

**⑥ 결과: 노드 3대 모두 `Ready`**
![노드 Ready](images/troubleshooting/F04_nodes_ready.png)

</details>

### 3. `sudo kubectl`을 쓰니 엉뚱한 주소(127.0.0.1:8080)로 접속
- **증상**: swap 문제를 해결한 뒤에도 `sudo kubectl get nodes`가 실패. 이번에는 6443이 아니라 `127.0.0.1:8080`에 연결하려 함
- **확인**: 명령은 똑같은데 에러 주소가 바뀜 → 새로 생긴 문제로 판단
- **원인**: `sudo`로 실행하면 **root 사용자의 환경**(홈 디렉터리)에서 kubeconfig를 찾음. root에는 `~/.kube/config`가 없으니 kubectl이 기본값인 `localhost:8080`으로 접속을 시도
- **해결**: `sudo` 없이 `kubectl get nodes` 실행
- **배운 점**: `sudo`는 root의 권한만 잠깐 빌리는 게 아니라 **root의 탈을 쓰고 실행**하는 것이다. "현재 사용자의 파일"을 참조하는 명령에서는 결과가 완전히 달라질 수 있다

### 4. IIS에 새 index.html을 올렸는데 외부 브라우저에는 초기 화면만 보임
- **증상**: `C:\inetpub\wwwroot\index.html`을 올바른 경로에 만들었는데 호스트 PC 브라우저에서는 IIS 기본 화면만 보임
- **확인**: IIS 기본 화면은 보이니 **방화벽 문제는 아님** → 서버 내부 브라우저에서는 새 페이지가 정상 → 파일 문제도 아님
- **원인**: 호스트 브라우저가 이전 응답을 **캐시**해 두고 서버 대신 캐시를 보여 줌
- **해결**: `Ctrl + F5`(강력 새로고침)로 서버에서 다시 받아 옴
- **배운 점**: 문제 위치를 "방화벽 → 서버 → 파일 → 클라이언트" 순서로 하나씩 지워 나가면 원인이 남는다. 캐시는 성능을 위한 기능이지만 보안상 위험도 될 수 있다

### 5. 비root 사용자 설정을 추가한 Dockerfile 빌드 실패
- **증상**: Dockerfile에 새 사용자를 만드는 `RUN` 줄을 추가한 뒤 `docker build` 실패
- **확인**: 에러가 `RUN` 줄, 그중 사용자 생성 명령에서 발생한 것 확인
- **원인**: 10분 넘게 다시 읽어도 못 찾았던 **오타**
- **해결**: `vi`로 수정 후 재빌드
- **배운 점**: 에러가 나면 **철자부터 점검**한다. 급하게 치지 말고 다 친 다음 꼼꼼하게 확인한다

### 6. 장애 대응 훈련 (강사 배포 스크립트)
| 장애 | 확인 | 원인 | 조치 | 배운 점 |
|---|---|---|---|---|
| 재부팅하면 웹 서비스가 자동으로 안 켜짐 | `systemctl status`의 `Loaded` 줄 `disabled` | 부팅 시 자동 시작 해제 | `systemctl enable` 후 재부팅 확인 | `start`(지금 실행)와 `enable`(부팅 시 실행)은 다르다. 재부팅 때 터지는 **잠재 장애** |
| 재시작하면 웹 서버 기동 실패 | `apachectl configtest` | 설정 파일 지시어 오타 `ServerNmae` | 수정 → `Syntax OK` → restart → `curl` 200 | 실행 중인 서비스는 설정을 메모리에 들고 있어서 설정 오류는 **재시작할 때 드러난다**. 재시작 전에 문법 검사부터 |

<details>
<summary><b>그 밖에 겪은 네트워크 이슈와 팀 잔여 위험</b></summary>

| 이슈 | 원인 | 배운 점 |
|---|---|---|
| VMware 대역 변경 후 `ssh`·`scp`가 `Connection timed out` | 기존 VM의 고정 IP가 바뀐 대역에 없음 | timeout(응답 없음)과 refused(포트 닫힘)를 구분하면 원인 계층을 좁힐 수 있다. 대역을 바꾸기 전에 영향 범위부터 정리 |
| dock01 ufw는 22/80/443만 허용했는데 8081, 30080이 외부에서 접속됨 (팀 잔여 위험) | Docker가 포트를 게시할 때 iptables에 직접 규칙을 넣어 ufw보다 먼저 처리됨 | 방화벽 규칙 목록보다 **실제 외부 접속 시험**이 진짜 검증이다 |
| 통합 매뉴얼의 netplan 예시가 `netplan generate`에서 실패 | `routes` 아래 `via`가 `to`와 같은 열에 있지 않음 | YAML은 공백 한 칸이 문법이다. 적용은 자동 롤백되는 `netplan try`로 |

</details>

<details>
<summary><b>팀 대표 장애 일지에서 함께 배운 것</b></summary>

| 장애 | 원인 | 배운 점 |
|---|---|---|
| VM 전체 복제 후 3대가 같은 DHCP IP를 받음 | 복제 시 `/etc/machine-id`와 SSH 호스트 키까지 복사됨 | VM을 복제하면 MAC 외에도 machine-id, SSH 호스트 키, 호스트명, IP를 따로 초기화 |
| IIS가 서버 안에서는 열리는데 외부에서 접속 불가 | Windows 방화벽 TCP 80 인바운드 규칙 비활성 | 서비스 → 포트 수신 → 방화벽 → 외부 시험 순서로 검증 |
| 다른 부서 폴더에 접근 가능 | NTFS 상위 폴더 권한 상속 | 그룹 단위 권한 + 상속 정리 + 허용·차단 양쪽 시험 |
| 컨테이너 Up인데 403 Forbidden | 바인드 마운트가 이미지 안의 웹 문서를 가림 | 403이면 컨테이너 안의 실제 마운트 경로부터 확인 |

</details>

---

## 💡 배운 점 — 이론에서 실무로

비전공자로서 이론으로만 알던 개념을 이번 프로젝트에서 처음으로 **직접 손으로 확인**했습니다. SSH 접속과 SCP 파일 복사 같은 사소한 것부터 서비스 상태 확인과 설정 변경, 컨테이너 운용, 이미지로 Pod를 띄우는 것까지 모두 처음 해 본 실무였습니다.

### 네트워크
| 이론으로 알던 것 | 실무에서 직접 겪은 것 |
|---|---|
| 서브넷과 게이트웨이 | VMnet8을 설계하면서 `.1`은 호스트 어댑터, `.2`는 NAT 게이트웨이, DHCP 범위는 피해서 고정 IP를 배치해야 한다는 걸 알게 됨 |
| 고정 IP 설정 | Ubuntu는 netplan YAML, Windows는 어댑터 속성. cloud-init이 netplan을 덮어쓸 수 있고, YAML은 공백 한 칸이 문법이라는 것 |
| DHCP | DHCP 서버는 MAC만 보는 게 아니라 OS 식별자로도 클라이언트를 구분 → VM을 복제하면 다른 VM이 같은 IP를 받을 수 있음 |
| TCP 3-way handshake | Wireshark에서 SYN, SYN-ACK, ACK를 직접 캡처 |
| 방화벽 허용/차단 | DROP이면 `timeout`, 포트가 닫혀 있으면 `refused` → 에러 메시지만으로 원인 계층을 추측 |
| 방화벽 규칙 | ufw 목록에 없는 포트도 Docker가 넣은 iptables 규칙으로 열릴 수 있음 → 규칙 목록보다 실제 접속 시험이 진짜 검증 |
| MAC 주소와 IP 주소 | 외부로 나가는 패킷의 목적지 IP는 인터넷이지만 목적지 MAC은 게이트웨이 (L2와 L3의 역할 차이) |
| ARP | ARP 캐시가 남아 있으면 MAC 주소 교환 자체가 일어나지 않음 → 캡처 전에 `arp -d *`로 비움 |
| 캐시 | 브라우저 캐시 때문에 서버에서 바꾼 페이지가 안 보일 수 있음 → `Ctrl + F5` |
| HTTP와 HTTPS | 같은 페이지라도 외부 HTTPS 구간은 암호화, 리버스 프록시 뒤 내부 구간은 평문 → "HTTPS 적용"이 모든 구간 암호화를 뜻하지는 않음 |
| NAT, Host-Only, Bridge | 보안성, 외부 통신, IP 충돌을 기준으로 직접 비교해서 선택 |
| 포트 포워딩 | 호스트 포트 → 컨테이너 포트, NodePort, k3d 포트 매핑, socat까지 계층마다 포트를 넘기는 방식이 다름 |
| 오버레이 네트워크 | Pod와 Service가 서버 대역과 별개의 내부 대역(10.42, 10.244 등)을 씀 |

### 서버·보안
| 이론으로 알던 것 | 실무에서 직접 겪은 것 |
|---|---|
| 공개키 암호 | SSH 키를 만들고 공개키를 등록한 뒤 비밀번호 로그인을 막음. `sshd -T`로 "설정 파일"이 아니라 "실제 적용 값"을 확인 |
| 최소 권한 원칙 | root SSH 차단, sudo 일반 계정, 컨테이너 비root 실행, Windows 부서별 폴더 권한 분리 |
| 서비스(데몬) | `start`(지금 실행)와 `enable`(부팅 시 자동 실행)은 서로 다른 설정 |
| 설정 파일 | 실행 중인 서비스는 설정을 메모리에 들고 있어서, 설정 오류는 재시작할 때 드러남 |
| 정보 노출 | 웹 서버 버전 정보와 디렉터리 목록이 공격자에게 단서(CVE 검색, 파일 유출)가 될 수 있어 비활성화 |
| 로그 | access 로그, journalctl, Windows 이벤트 ID 4624/4625로 "누가 언제 접속했는지" 추적 |
| 패치 관리 | `apt update`(목록만 갱신)와 `upgrade`(실제 설치)의 차이, 단계적 배포로 보류되는 패키지 |
| 메모리 관리 | Kubernetes는 swap이 켜져 있으면 kubelet이 기동되지 않음. 마스터뿐 아니라 **모든 노드**에 같은 설정이 필요 |
| 권한 상승 | `sudo`는 root의 환경(홈 디렉터리)으로 실행되어 `~/.kube/config` 같은 사용자 파일을 찾지 못할 수 있음 |

> 🔁 **여러 장애에서 찾은 공통 패턴 — "지금 적용"과 "재부팅 후에도 유지"는 다른 설정이다**
> swap(`swapoff -a` vs `/etc/fstab`), 서비스(`start` vs `enable`), 방화벽(즉시 적용 vs `--permanent`), IP(`ip addr add` vs netplan)는 모두 **런타임 설정과 영구 설정이 따로** 있다. kubeadm swap 장애, Vagrant kubelet 재시작 장애, 서비스 disabled 장애가 모두 이 차이에서 생겼다. 그래서 설정을 바꾼 뒤에는 **재부팅 후에도 유지되는지까지 확인해야 설정이 끝난 것**이라고 기준을 세웠다.

### 컨테이너·Kubernetes
| 이론으로 알던 것 | 실무에서 직접 겪은 것 |
|---|---|
| 가상화와 컨테이너 | 같은 Kubernetes라도 PC 사양(중첩 가상화)에 따라 VM 방식과 컨테이너 방식 중 골라야 함 |
| 확장성·가용성 | `kubectl scale`로 복제본 조정, Pod를 지워도 Deployment가 새 Pod를 만들어 2/2 유지 |
| 무중단 배포 | 롤링 업데이트(1.0 → 2.0)와 롤백 |
| 설정과 코드 분리 | ConfigMap으로 설정값을 이미지 밖으로 분리 |
| 볼륨 | 바인드 마운트는 이미지 안의 같은 경로를 덮어씀 |

### 협업·문서
- **문서도 인프라의 일부**: 여러 사람이 각자 환경에서 쓴 문서를 합치니 같은 값(포트, DNS, 계정명)이 다르게 적힌 곳이 생김 → 한 곳(IP·포트 표)을 기준으로 삼는 **단일 기준 문서(SSOT)** 의 필요성
- **교차 검증의 가치**: 작성자는 당연하게 여긴 순서(VM 설치 전에 네트워크 설정)가 처음 보는 사람에게는 막히는 지점이 됨
- **변경 관리와 스냅샷**: 대역 변경, 장애 주입 전에는 영향 범위를 정리하고 스냅샷을 찍어 둠
- **재현 가능한 문서**: 처음 보는 사람이 따라 할 수 있게 "명령어 + 기대 결과 + 왜 하는지"를 함께 적음
- **AI와 팀원**: 막힐 때 AI로 원인을 찾기도 했지만, 팀원과 함께 논의했을 때 더 많은 정보를 얻었고 같이 해결한 경험이 더 값졌음. 검색·AI로 얻은 명령은 OS 버전에 맞는지 직접 확인해야 한다는 것도 배움

---

## 🪞 회고와 다음 단계

**잘한 점**
- - 팀 전원이 같은 IP 체계를 쓰도록 설계해서 서로의 화면을 보고 바로 지원할 수 있었다.
- 모두가 PM의 지휘에 따라 협조적이고 긍정적인 태도를 유지하여 프로젝트가 순탄하게 흘러갔다.
각자가 맡은 부분은 모두가 최선을 다해 책임감있게 진행하려고 하였고, 본인의 담당에 있어서는 무슨 일이 있어도 다른 팀원을 도와주려는 모습을 보이는 팀원들로 인해, 사기가 높아지고 프로젝트의 품질도 좋아지는 결과를 얻게 되었다.
- 팀 도전 과제 중 HTTPS를 적용하고, Wireshark로 암호화 구간과 평문 구간을 직접 확인했다

**아쉬운 점**
- 팀에서는 아쉬운 부분을 찾을 수 없었다.
개인적으로는 프로젝트였던만큼, 수업 시간을 넘어 더 많은 지식을 적용해보려는 시도를 해봤으면 좋았을 것 같다. 수강생들에 비해 수업시간에 배운 것들만을 사용해야 한다는 생각을 더 많이 했던 것 같아 아쉬웠다.
- IP, 호스트네임 등의 통일 담당이었던것에 반해, 프로젝트 초기 대응이 늦어 완벽한 합치가 불가능했음을 느꼈다. 더 빠르게 대응했다면 더 좋은 결과를 낳을 수 있지 않았을까 생각했다.

**다음에 해 볼 것**
- 프로젝트를 시작하기 전 날, 프로젝트의 전체적 흐름 등을 미리 파악하고, 역할에 따라 발빠르게 대처해야할 목표 확인을 먼저 진행해야겠다는 생각이 들었다.
- 네트워크와 IP를 담당한 입장으로서는, NIC를 2개 설정해보면 실무와 더 가까운 인프라 구축이 가능하지 않을까 하여 적용해보고 싶다.

**협업 방식 평가**
- 비전공자도 많고, 각자의 능력 편차가 많은 상황이었음에도 불구하고 일단은 그 무엇보다 PM의 존재로 인해 최선의, 최고의 결과를 도출할 수 있었다고 생각한다.
팀원 모두와의 소통을 위해 항상 시간을 들여 반응해주고, 팀원의 의견에 귀기울여주었으며, 노션과 개인 드라이브를 기꺼이 관리하고 열어주는 등 물심 양면으로 노력하여 최고의 결과를 도출했다.
이에 더해, 팀원이 모르는 내용을 함께 고민하고 해결해주는 폭넓은 지식을 가진 팀원과, 팀 작업에 그 누구보다 최선을 다해 임하는 전문성 높은 팀원 등의 에너지가 더해져 더할 나위 없는 협업 방식이 이루어졌다.
함께 하는 팀원들의 참여도가 상당히 높았던 것까지 더해져, 이번의 PM과 팀원들은 좋은 의미로 기억에 깊게 남았다.

**소감**
인프라 보안 강의 수강을 시작하면서도 정말 많은 것들을 배웠지만, 첫 프로젝트를 진행하면서 더욱 더 많은 것들을 배우고 또 배우는 시간을 가졌던 것 같습니다!
인프라 구조 학습의 관점으로 바라본다면, 아주 사소하게 SSH 접속과 SCP 파일 복사부터 시작해서 여러 서비스들의 상태 확인과 설정 및 변경, 도커 컨테이너의 운용과 이미지를 사용한 파드 구동까지 정말 너무나도 다양한 것들의 실무 적용 방식을 새로 배우고 또 익혔던, 저에게는 정말 알차고도 유의미한 시간이었었고,
프로젝트를 ‘함께’ 진행하는 것의 관점으로 바라본다면, 아낌없이 베풀어주던 PM과 팀원들 덕분에 제 입장에서는 팀원 모두에게 배우는 것들은 너무도 많았고, 베푸는 것은 턱 없이 부족했던 시간이 아니었나 싶습니다.
배운 점은 너무나도 많았고, 어려웠던 점은 모두의 덕분에 없었으며, 기여한 점은 한 없이 작았지만, 염치없게도 또 좋은 기회가 생긴다면 함께 프로젝트를 진행해보고싶다는 생각이 드는 팀이었습니다. 제 인생의 첫 프로젝트를 좋은 기억으로 남게 해준 PM님과 모든 팀원분들께 진심으로 감사드립니다.

---

## 📁 저장소 구조

```
.
├── README.md
├── .gitignore               # 개인키·인증서·kubeconfig·패킷 원본 제외
├── docs/
│   └── architecture/        # 구성도 (k3d / Vagrant / kubeadm)
├── docker/                  # 본인 Dockerfile, nginx 설정
├── https/                   # nginx HTTPS 리버스 프록시 설정 발췌
└── images/
    ├── server/              # S1~S6 증빙 (mjg-ks-web)
    ├── container/           # C1~C5 증빙 (mjg-ks-doc)
    ├── https/               # 인증서, 브라우저, Wireshark 비교
    └── troubleshooting/     # 장애 일지 캡처
```

---

<sub>※ 교육 과정의 가상 기업 시나리오로 진행한 프로젝트이며, 모든 실습은 개인 PC의 가상 환경에서만 수행했습니다.</sub>
