# [2026-12-11] Vagrant 부팅 대기(SSH 멈춤) 현상과 헤드리스 모드 진단 한계

- **상황**: 1주차 실습 랩 구축 목표. VirtualBox 7.2 + Vagrant로 Ubuntu 24.04 기반 `target`과 `attacker` VM 2대를 명령 한 줄(`vagrant up`)로 띄우던 중, `attacker` VM이 `Waiting for machine to boot. This may take a few minutes...` 단계에서 멈춘 것처럼 진행되지 않음.
- **AI에게 한 요청**:
  - 사용한 AI: Antigravity (Gemini)
  - 프롬프트: (초기 랩 구축 요청 후 멈춘 터미널 스크린샷을 첨부하며) `"여기서 멈췄어"`
- **AI의 답과 틀린 지점**:
  - AI가 처음 작성해 준 `Vagrantfile`에 `vb.gui = false` (헤드리스 모드)가 기본 설정되어 있었고, 부팅이 멈추자 Windows WSL/Hyper-V 충돌이나 커널 패닉(거북이 모드) 가능성을 우선 의심하며 콘솔 확인을 안내함.
  - 실제로는 `attacker` VM이 커널 패닉으로 멈춘 것이 아니라 **이미 정상 부팅되어 로그인 프롬프트까지 뜬 상태**였으며, 헤드리스 설정 때문에 사용자가 이를 터미널 로그만으로 알 수 없었던 것이 문제였음.
- **틀린 것을 알아차린 방법**:
  - VirtualBox GUI 관리자에서 `attacker` VM의 화면을 직접 열어(`Show`) 확인한 결과, 오류나 커널 패닉 없이 정상 로그인 화면이 표시되었음.
  - 기본 계정으로 로그인해 내부망 `ping` 테스트를 직접 수행해 네트워크 통신이 정상임을 확인함.
- **원인 분석**:
  - AI가 리소스 절약을 위해 `vb.gui = false`를 기본값으로 제안하면서, 초기 구축·디버깅 단계에서 VM 부팅 화면을 직접 관찰할 수 없는 맥락을 놓침.
  - 또한 Vagrant의 `Waiting for machine to boot` 메시지는 부팅 자체가 멈췄을 때뿐 아니라 SSH 핸드셰이크가 지연될 때도 동일하게 출력되므로, 터미널 로그만으로는 실제 VM 상태를 단정할 수 없었음.
- **해결 과정**:
  1. PowerShell에서 멈춘 상태를 확인하고 임의로 강제 종료(`destroy`)하지 않고 VirtualBox 관리자를 열어 VM 화면을 직접 확인.
  2. VM 화면에 로그인 프롬프트가 정상 출력된 것을 확인하고, 기본 계정으로 로그인해 네트워크 인터페이스와 통신(`ping`)이 살아 있음을 검증.
  3. 이후 `vagrant status`로 두 VM 모두 `running (virtualbox)` 상태임을 확인.
- **배운 점**:
  - Vagrant 등 자동화 도구가 CLI에서 멈춘 것처럼 보여도 AI의 추측만으로 VM을 삭제·재설치하지 않고, **실제 하이퍼바이저 콘솔 화면과 VM 내부 상태(`ip a`, `systemctl status ssh`)를 먼저 확인**해야 함.
  - 다음부터 초기 랩을 구축할 때는 디버깅이 끝날 때까지 GUI 확인 방법을 함께 확보해 둘 것.
