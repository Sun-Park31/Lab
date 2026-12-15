# Kali VM 네트워크 프로파일 트러블슈팅 (NetworkManager / nmcli)

> 2026-12-15 | VirtualBox 7 + Kali Linux 2대 (둘 다 같은 원본에서 복제)
>
> - **1부**: attacker kali — 재부팅 후 인터넷이 안 됨 (프로파일끼리 eth0 쟁탈)
> - **2부**: 다른 칼리 — 같은 문제를 미리 막으면서 프로파일을 직접 만들기

## 환경

| 항목 | 내용 |
|---|---|
| 하이퍼바이저 | VirtualBox 7 (Windows 호스트) |
| 게스트 | Kali Linux, NetworkManager로 네트워크 관리 |
| 목표 | eth0 = NAT (DHCP), eth1 = Host-only (고정 IP) |

---

## 명령어 정리

```bash
# ── 조회 ──
nmcli con show                       # 프로파일 목록 + 붙어 있는 장치
nmcli con show --active              # 지금 활성화된 프로파일만
nmcli con show host-only             # 이 프로파일의 모든 속성 + 값
nmcli con show host-only | grep ipv4 # ipv4 속성만 필터
nmcli -f connection.interface-name,connection.autoconnect,ipv4.method,ipv4.addresses \
      con show host-only             # 필요한 속성만 골라서 조회

# ── 속성 목록·설명 찾기 ──
nmcli con mod host-only ipv4.<Tab><Tab>   # 쓸 수 있는 속성 목록 (자동완성)
nmcli con mod host-only ipv4.method <Tab><Tab>   # 넣을 수 있는 값 목록
nmcli con edit host-only             # 대화형 편집기
#   nmcli> print ipv4                # ipv4 속성 전부
#   nmcli> describe ipv4.method      # 속성 설명 + 가능한 값
#   nmcli> quit
man nm-settings-nmcli                # 전체 속성 공식 문서 (/검색어, n 다음)

# ── 새로 만들기 ──
nmcli con add \
  ifname eth0 \
  con-name nat \
  type ethernet \
  ipv4.method auto

# ── 수정 ──
sudo nmcli con mod "Wired connection 1" \
  connection.interface-name eth1 \
  connection.id host-only
nmcli con mod host-only ipv4.method manual ipv4.addresses 192.168.56.70/24
nmcli con mod nat +ipv4.dns 1.1.1.1  # 값 추가 (+ 없으면 덮어쓰기, -는 제거)

# ── 적용 ──
nmcli con up nat
nmcli con up host-only

# ── 확인 ──
ip a
ping -c 2 8.8.8.8                    # 인터넷 연결
ping -c 2 google.com                 # 이름 해석(DNS)까지
```

---

## 1부. attacker kali: 재부팅 후 인터넷 안 됨

### 1. 증상

```
Temporary failure resolving 'http.kali.org'
```

- 디스크 확장 작업 중 `apt install`이 실패
- **resolving** 실패 = DNS(이름 → IP) 단계에서 실패
- 재부팅 전에는 `nmcli con up nat`으로 잘 동작했음

### 2. 상태 확인

```
eth0: inet 192.168.56.99/24               ← Host-only 대역의 고정 IP
      inet6 fd17:625c:f037:2:...  dynamic ← VirtualBox NAT 엔진의 IPv6 프리픽스
eth1: (IP 없음)
```

- eth0은 **NAT에 연결되어 있는데** Host-only용 고정 IP 설정을 쓰고 있음
- eth1은 아무 설정도 못 받음

```
NAME                DEVICE
Wired connection 1  eth0
nat                 --      ← 프로파일은 살아 있는데 장치에 안 붙음
```

### 3. 원인

| | Wired connection 1 | nat |
|---|---|---|
| interface-name | **`--` (아무 장치나 가능)** | eth0 |
| autoconnect | yes | yes |
| ipv4.method | manual (192.168.56.99/24) | auto |

- 부팅할 때 eth0에 붙을 수 있는 후보가 둘 → NM이 `Wired connection 1`을 골라 eth0에 붙임
- `nat`은 eth0을 뺏겨서 갈 곳이 없고, eth1은 빈손
- 재부팅 전에 잘 됐던 건 `con up nat`으로 **직접** 붙였기 때문. 부팅할 때 어떤 프로파일을 자동으로 붙일지는 별개의 문제

### 4. 해결

```bash
sudo nmcli con mod "Wired connection 1" \
  connection.interface-name eth1 \
  connection.id host-only
nmcli con up nat
nmcli con up host-only
```

```
NAME       DEVICE
nat        eth0
host-only  eth1
```

### 5. 헷갈렸던 것들

- **"Wired connection 1"의 1은 eth1이 아님**: NM 자동 프로파일은 1부터 번호를 붙이고, 보통 1번이 eth0에 붙음
- **번호 체계 세 가지**
  - VirtualBox 어댑터: 1, 2, 3, 4
  - 리눅스 인터페이스: eth0, eth1
  - NM 자동 프로파일: Wired connection 1, 2
  - → 어느 어댑터가 어느 eth인지는 **MAC 주소**로 대조
- **장치 vs 프로파일**: `nmcli con mod ○○○`의 ○○○는 **프로파일 이름**. `eth1`(장치 이름)을 넣으면 안 됨
- **저장 ≠ 적용**: `con mod`는 프로파일만 수정. `con up`으로 다시 올려야 반영됨 (시스코의 running-config / startup-config와 비슷한 구분)
- **bash**
  - 공백이 있는 이름은 따옴표 필수 (word splitting)
  - 줄 끝 `\` 앞에 공백이 없으면 다음 줄과 붙어 버림 (`"Wired connection 1"ipv4.method`)
  - `\`로 줄을 이을 때 나오는 `>`는 보조 프롬프트 PS2

---

## 2부. 다른 칼리: 프로파일 직접 만들기 (재발 방지)

1부에서 배운 대로, 이번에는 **처음부터 장치마다 담당 프로파일을 하나씩** 정해 두는 걸 목표로 함.

### 1. `con add` 시행착오

**첫 시도 (실패)**
```bash
nmcli con add nat \
ipv4.adrresses auto \
```

| 문제 | 이유 |
|---|---|
| `con add nat` | `con mod`는 이미 있는 프로파일이라 이름만 쓰면 되지만, `con add`는 새로 만드는 거라 **이름·종류·장치**를 전부 `키 값` 쌍으로 줘야 함 |
| `adrresses` | 오타 (`addresses`). 탭 자동완성을 쓰면 안 생김 |
| `ipv4.addresses auto` | `auto`(DHCP)는 **주소를 받는 방식**이라 `ipv4.method`의 값 |

**두 번째 시도**
```bash
nmcli con add ifname eth0 con-name nat ipv4<Tab>
```
- 자동완성 목록에 `ipv4.*`는 안 나오고 **`type`**이 나옴 → `type`이 빠졌다는 힌트
- NM은 연결 **종류를 모르면** 그 연결이 어떤 속성을 가질 수 있는지도 모름 (이더넷이냐 와이파이냐에 따라 속성이 다름)

**완성**
```bash
nmcli con add \
  ifname eth0 \
  con-name nat \
  type ethernet \
  ipv4.method auto
```

### 2. 이미 만들어져 있었음

- 엔터 치기 직전, 화면 위쪽에 `Connection 'nat' (cada3df2-...) successfully added` 가 보임
- 앞에서 탭을 누르다가 엔터가 들어가서 **이미 `nat`이 생성**된 상태였음
- NM은 **같은 이름의 프로파일을 또 만들어도 막지 않음** (UUID만 다르게 두 개 생김) → `con up nat`이 어느 쪽을 올릴지 헷갈리고, 부팅할 때 eth0 쟁탈전이 또 생길 수 있음
- 해결: 새로 만들지 않고 `nmcli con show`로 확인 후 `con mod`로 필요한 것만 수정
  - `con mod`는 **적어 준 속성만** 바꾸고 나머지는 저장된 값 그대로 유지
  - 참고: 이더넷 프로파일은 `ipv4.method`를 안 넣으면 기본값이 `auto`

### 3. 프로파일 이름 바꾸기

```bash
nmcli con mod "Wired connection 1" ipv4.id host-only        # 실패
nmcli con mod "Wired connection 1" connection.id host-only  # 성공
```

- 이름은 IP 설정이 아니라 **프로파일 자체**에 관한 속성 → `connection` 그룹
- 속성 그룹 정리

| 그룹 | 담당 | 예 |
|---|---|---|
| `connection.*` | 프로파일 자체 | `id`(이름), `interface-name`(담당 장치), `autoconnect` |
| `ipv4.*` | IPv4 통신 | `method`, `addresses`, `gateway`, `dns` |

- 이름을 바꾼 다음부터는 새 이름(`host-only`)으로만 찾을 수 있음
- 공백 없는 이름을 쓰면 따옴표가 필요 없어서 편함

### 4. 고정 IP로 바꾸기

```bash
nmcli -f ipv4.method con show host-only
# ipv4.method: auto   ← 아직 DHCP 방식
nmcli con mod host-only ipv4.method manual
nmcli con up host-only
```

- 주소만 넣고 방식이 `auto`로 남아 있으면, DHCP로도 받고 넣어 준 주소도 붙어서 **IP가 두 개** 생길 수 있음
- `manual`은 "주소를 직접 줄게"라는 뜻이라 **`ipv4.addresses`가 비어 있으면 NM이 거부** → 이럴 땐 method와 addresses를 한 명령에 같이 넣기
- 이번에도 `con mod` 다음 **`con up`** 해야 적용됨 (재부팅은 필요 없음)

### 5. 결과

```
eth0: inet 10.0.2.15/24     ... dynamic   valid_lft 86389sec   ← NAT, DHCP
eth1: inet 192.168.56.70/24 ...           valid_lft forever    ← Host-only, 고정
```

**`ip a`로 DHCP / 고정 구분하기**
- DHCP: `dynamic`이 붙고, `valid_lft`가 **남은 임대 시간**(초)으로 줄어듦
- 고정: `dynamic` 없음, `valid_lft forever`

### 6. 덤으로 발견: 두 칼리의 UUID가 같음

- 2부 칼리의 `host-only` UUID(`83c7581b-...`)가 1부 칼리와 **완전히 같음**
- 같은 원본에서 복제해서 NM 프로파일 파일까지 그대로 복사된 것
- VM 하나 안에서는 문제없지만, 복제하면 **`/etc/machine-id`**도 같이 복사됨 → 같은 네트워크에서 DHCP 클라이언트 ID가 겹쳐 **같은 IP를 받는** 문제가 생길 수 있음
- 템플릿에서 VM을 찍어 낼 때는 machine-id, SSH 호스트 키를 초기화하는 게 정석

---

## 재발 방지 체크리스트

- [ ] 새 VM(특히 복제본)은 먼저 `nmcli con show`로 자동 프로파일(`Wired connection N`)부터 확인
- [ ] **장치 하나에 자동 연결 프로파일 하나**: 모든 프로파일에 `connection.interface-name` 지정
- [ ] 쓰지 않는 자동 프로파일은 삭제하거나 다른 장치 전용으로 돌려쓰기
- [ ] 프로파일 이름은 공백 없이 (`nat`, `host-only`)
- [ ] `con mod` 다음엔 반드시 `con up`
- [ ] 만들기(`con add`) 전에 같은 이름이 이미 있는지 확인
- [ ] 설정 후 **재부팅 테스트**로 부팅 시에도 같은 결과가 나오는지 확인

---

## 보안 관점 메모

| 주제 | 관제 / 침해대응 | 취약점 진단 |
|---|---|---|
| 재부팅 시 초기화 | 감염 의심 서버는 재부팅 전에 메모리 덤프 (휘발성 증거) | cron, systemd, `.bashrc` 등 지속성(Persistence) 위치 점검 |
| polkit (`nmcli`가 sudo 없이 동작) | `pkexec` 이상 실행 탐지 | polkit 규칙 점검, PwnKit(CVE-2021-4034) |
| NM 프로파일 비밀 값 (`nmcli con show -s`) | 일반 계정의 `/etc/NetworkManager/system-connections/` 접근 감시 | 해당 파일이 root 소유, 권한 600인지 점검 (ATT&CK T1552) |
| NIC 혼동 | 서버가 엉뚱한 망 쪽 NIC로 통신 → 망 분리 위반 탐지 | 인터페이스-망 매핑, 예측 가능한 인터페이스 이름(`enp0s3` 등) |
| `con mod`의 덮어쓰기 | - | 원격 작업 시 `+`/`-` 없이 IP를 덮어써서 접속이 끊기는 사고 주의 |
| DHCP 임대 | 로그의 IP가 그 시점에 어느 PC였는지 → DHCP 로그를 SIEM에 같이 수집 | DHCP 스누핑, 불법 DHCP 서버 점검 |
| 복제 이미지 | machine-id가 겹치면 EDR·SIEM에서 두 호스트가 하나로 보임 | 골든 이미지 배포 시 machine-id, SSH 호스트 키(`/etc/ssh/ssh_host_*`)가 서버마다 다른지 |
| 셸 word splitting | - | 스크립트에서 `"$var"`처럼 따옴표로 감쌌는지 (인자 주입 방지) |
| 셸 히스토리 | `~/.zsh_history`, `~/.bash_history`는 공격자 명령 기록 증거 | `HISTSIZE`, `HISTTIMEFORMAT` 설정, 히스토리 파일 권한 |

---

## TODO

- [ ] 두 칼리 모두 재부팅 후 `nmcli con show`가 그대로 유지되는지 확인
- [ ] 복제 VM의 `/etc/machine-id` 겹침 여부 확인

> 관련: 같은 날 먼저 진행한 디스크 확장 → `2026-12-15-kali-disk-resize-troubleshooting.md`
