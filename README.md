# Blue Team Quest — 실습 랩 & 보안관제 코드 저장소

> 13주 동안 내가 만든 웹앱을 공격하고, 그 공격을 탐지·대응하는 보안관제(SIEM · ML · SOAR) 시스템을 직접 구축하는 프로젝트입니다.

- **작성자**: 이인호 (`Amyze01`)
- **포트폴리오**: https://amyze01.github.io
- **진행 기간**: 2026.12.07 ~ 2027.03.05 (13주)

---

## 1. 도구 선택 및 이유 (Week 1)

| 영역 | 선택한 도구 | 선택 이유 |
|---|---|---|
| 가상화 | **VirtualBox** | 무료 오픈소스 하이퍼바이저로 실제 OS 커널·`systemd`·`syslog`를 그대로 다룰 수 있어 추후 SIEM 로그 수집 실습에 유리함 |
| 랩 자동화 (IaC) | **Vagrant** | `Vagrantfile` 하나로 `target`과 `attacker` VM을 명령 한 줄(`vagrant up`)에 동일하게 재구축할 수 있음 (1주차 도전 목표) |
| 서버 OS | **Ubuntu 24.04 LTS** | 장기 지원(LTS) 리눅스 배포판으로 웹앱·보안 도구·로그 수집 에이전트 호환성이 높음 |
| 네트워크 격리 | **Host-Only (`private_network`)** | 취약점 웹앱이 외부 인터넷/공유기에서 절대 접근되지 않도록 로컬 내부망으로 분리 |
| 포트폴리오 | **순수 HTML / CSS / JS** | 빌드 도구 의존성 없이 GitHub Pages에 즉시 배포 가능하며, 모든 코드를 직접 이해하고 설명 가능 |

---

## 2. 디렉터리 구조

```text
blue-team-quest/
├── lab/
│   ├── Vagrantfile        # Ubuntu 24.04 target & attacker VM 자동 구축 정의
│   └── .env.example       # 내부망 IP 설정 예시 (실제 .env는 .gitignore 처리)
├── logs/                  # 주 2건 이상 문제 해결 로그 (날짜별 마크다운)
├── .gitignore             # 민감 정보 및 임시 VM 파일 제외
└── README.md
```

---

## 3. 실습 랩 실행 방법

> 사전 요구사항: VirtualBox, Vagrant 설치

```powershell
# 1. lab 폴더 이동
cd lab

# 2. 환경변수 파일 준비 (최초 1회)
copy .env.example .env

# 3. 랩 전체 생성 및 실행 (명령 하나로 구축)
vagrant up

# 4. 상태 확인
vagrant status

# 5. 공격자 VM 접속 후 타겟 검증
vagrant ssh attacker
# (VM 내부에서) ping -c 2 <TARGET_IP>
# (VM 내부에서) curl -I http://<TARGET_IP>
# (VM 내부에서) nmap -sV -p 80 <TARGET_IP>

# 6. 랩 전체 초기화 및 재구축
vagrant destroy -f; vagrant up
```

---

## 4. 보안 원칙
- 모든 공격 실습은 내 PC 내부의 격리된 VirtualBox 랩에서만 수행합니다.
- 취약점을 포함한 웹앱은 외부 인터넷에 절대 노출하지 않습니다.
- 비밀번호, API 키, 내부 IP 설정(`.env`), 원본 로그는 GitHub에 업로드하지 않습니다.
