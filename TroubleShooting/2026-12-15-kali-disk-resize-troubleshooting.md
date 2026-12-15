# Kali VM 디스크 확장 트러블슈팅 (20GB → 40GB)

> 2026-12-15 | VirtualBox 7 + Kali Linux (attacker kali, 복제본)

## 환경

| 항목 | 내용 |
|---|---|
| 하이퍼바이저 | VirtualBox 7 (Windows 호스트) |
| 게스트 | Kali Linux, 디스크 `attcker kali.vdi` (동적 확장) |
| 파티션 테이블 | MBR (`Disklabel type: dos`) |
| 기존 구조 | sda1 루트(ext4) / sda2 확장 파티션 / sda5 swap |

---

## 명령어 정리

```bash
sudo swapoff -a                    # swap 끄기
swapon --show                      # 아무것도 안 나오면 OK
sudo sfdisk -d /dev/sda > sda-table.bak   # (권장) 파티션 테이블 백업
sudo fdisk /dev/sda                # d → 2 (확장 파티션 삭제, sda5도 같이 삭제됨) → p → w
sudo apt install cloud-guest-utils
sudo growpart /dev/sda 1           # 파티션을 디스크 끝까지 확장
sudo resize2fs /dev/sda1           # ext4 파일시스템 확장 (마운트 상태에서 가능)
lsblk; df -h /                     # 확인
sudo findmnt --verify              # fstab 검증 (재부팅 전)
```

---

## 진행 과정

### 1. VirtualBox에서 디스크 크기 변경

- 경로: 파일 → 도구 → **Media** (VirtualBox 7부터 "가상 미디어 관리자"가 이 이름으로 바뀜)
- **에러**: `Failed to lock media` / `VBOX_E_INVALID_OBJECT_STATE`
  - 진행 바가 100%여도 실패한 것. 100%는 "작업이 끝났다"는 뜻이지 성공했다는 뜻이 아님
  - 창을 닫고 잠시 뒤 다시 적용하니 성공
  - 추정 원인: VM 종료 직후 vdi 파일 잠금이 아직 풀리지 않았음
- 체크 포인트: VM이 **완전히 꺼진 상태**여야 함 (저장 상태 X). 스냅샷(차분 디스크)이 있으면 실패하기 쉬움

### 2. 문제: swap이 루트 뒤를 막고 있음

```
Device     Boot    Start      End  Sectors  Size Id Type
/dev/sda1  *        2048 39684095 39682048 18.9G 83 Linux
/dev/sda2       39686142 41940991  2254850  1.1G  f W95 Ext'd (LBA)
/dev/sda5       39686144 41940991  2254848  1.1G 82 Linux swap / Solaris
```

- 파티션은 **바로 뒤의 연속된 빈 공간**으로만 늘릴 수 있음
- sda1(루트)과 새로 생긴 20GB 사이를 sda2/sda5(swap)가 가로막고 있음
- 해결: swap 파티션을 지우고, swap은 나중에 swapfile로 대체

### 3. 실수: 루트 파티션을 지울 뻔함

```
Command: d → 2     → sda2 삭제 (sda5도 같이 사라짐)
Command: d         → "Selected partition 1" → sda1 삭제됨!!
```

- 남은 파티션이 하나뿐이면 fdisk는 **번호를 묻지 않고 자동으로 선택**함
- `w`를 누르기 전이라 `q`로 나가서 무사히 원상 복구
- **교훈**
  - fdisk는 `w` 전까지 메모리 안에서만 바뀜 → 헷갈리면 `q`
  - `w` 전에 반드시 `p`로 결과 확인
  - 작업 전 `sudo sfdisk -d /dev/sda > sda-table.bak`로 파티션 테이블 백업해 두기

### 4. 왜 2만 지웠는데 5까지 사라졌나

- MBR 파티션 목차에는 칸이 **4개**뿐 → 그 이상 만들려고 쓰는 게 **확장 파티션**
- 확장 파티션(sda2) 영역 안에 별도의 목차(**EBR**)가 있고, 논리 파티션(sda5부터)은 거기에 적혀 있음
- 그래서 sda2를 지우면 그 안의 sda5도 같이 사라짐 (상자째 버리면 안에 든 것도 같이 버려짐)
- 참고: GPT는 기본 128칸이라 확장/논리 파티션 개념이 없음

### 5. 파티션 → 파일시스템 순서

- `growpart`: 파티션 테이블의 경계선만 옮김 → `lsblk`에서 늘어남
- `resize2fs`: ext4가 새 공간을 쓰게 함 → `df -h`에서 늘어남
- 둘의 결과가 다르면 두 번째 단계를 빼먹은 것
- ext4는 마운트 상태에서 **키우기**는 가능, **줄이기**는 언마운트해야 가능

### 6. fstab 정리

```
# UUID=31e07f61-...  none  swap  sw  0  0
```

- 지운 swap 파티션의 UUID가 fstab에 남아 있으면 부팅할 때 그 장치를 기다리느라 약 90초 멈춤 → 주석 처리
- 재부팅 전 `sudo findmnt --verify`로 검증 (fstab 오류 → emergency mode 진입 위험)

---

## 보안 관점 메모

| 주제 | 관제 / 침해대응 | 취약점 진단 |
|---|---|---|
| 파티션 삭제 ≠ 데이터 삭제 | 지워진 파티션도 `testdisk`로 복구해 증거 확보 가능 | 폐기 디스크 복구 가능 여부 점검 (`shred`, `dd`로 덮어쓰기) |
| MBR / EBR | 부트킷(Petya, TDL4) 탐지: 물리 디스크 직접 쓰기 이벤트 | Secure Boot, GPT/UEFI 사용 여부 |
| 디스크 가득 참 | 로그 디스크 사용률 알람, 로그 폭주로 디스크를 채우는 공격 | `/var`, `/var/log` 별도 파티션 분리, auditd `disk_full_action` |
| fstab | `/tmp`, `/dev/shm`에서 실행되는 프로세스 탐지 | `/tmp` 등에 `noexec,nosuid,nodev` 옵션 |
| 동적 디스크 | vdi 안에 삭제된 데이터 블록이 남아 있음 → 포렌식 증거 | VM 디스크·스냅샷 파일 접근 권한 점검 |

---

## TODO

- [ ] swapfile 생성

> 관련: 같은 날 이어서 발생한 네트워크 문제 → `2026-12-15-kali-network-profile-troubleshooting.md`
