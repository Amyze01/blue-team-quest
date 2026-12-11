# [2026-12-11] `already provisioned` 메시지와 달리 `target` VM의 내부망 IP가 누락된 문제

- **상황**: 1주차 실습 랩 구축 및 격리 통신 검증 중. `vagrant up` 출력에 `target: Machine already provisioned.`가 표시되어 `target` VM은 이미 모든 설정이 끝난 것으로 보고 `attacker` VM에서 `target`으로 통신 검증을 진행하려던 상황.
- **AI에게 한 요청**:
  - 사용한 AI: Antigravity (Gemini)
  - 프롬프트: `"여기서 멈췄어"` (이후 통신 검증 진행 중) `"타겟에 아이피설정이 안되어있는거같아"`
- **AI의 답과 틀린 지점**:
  - AI는 첫 스크린샷의 `==> target: Machine already provisioned.` 로그만 보고 "`target` VM은 이미 부팅과 설정까지 완료되었다"고 안내함.
  - 하지만 실제로는 `target` VM에 Host-Only 내부망 IP(`$TARGET_IP`)가 정상 할당되지 않아 `attacker`에서 `target`으로 통신할 수 없는 상태였음.
- **틀린 것을 알아차린 방법**:
  - AI의 "완료되었다"는 말만 믿지 않고, `attacker` VM에서 `target`으로 직접 연결 테스트(`ping`, `curl`, `nmap`)를 시도하고 `target`의 IP 설정 상태를 확인하여 Host-Only IP가 적용되지 않았음을 발견함.
- **원인 분석**:
  - AI가 Vagrant의 `already provisioned` 출력 문구를 "현재 네트워크와 서비스가 모두 정상 동작 중"이라는 의미로 과신함.
  - 실제로 Vagrant는 최초 1회 프로비저닝 플래그가 기록되면 이후 `vagrant up` 시 네트워크 어댑터나 프로비저닝을 다시 적용하지 않으므로, 이전 실행이 중간에 끊기거나 설정이 바뀐 경우 IP가 누락된 채 넘어갈 수 있음.
- **해결 과정**:
  1. `target` VM에 내부망 IP가 설정되지 않았음을 확인.
  2. `vagrant reload target --provision` 명령을 실행해 VirtualBox Host-Only 네트워크 어댑터 설정과 `nginx`·`ufw` 프로비저닝을 처음부터 다시 적용.
  3. 재적용 후 `attacker` VM에서 `target`을 향해 `ping`, `curl -I`, `nmap -sV -p 80`을 직접 실행해 `HTTP/1.1 200 OK` 및 `80/tcp open http nginx` 응답을 확인.
- **배운 점**:
  - 자동화 도구의 "이미 완료됨(`already provisioned`)" 로그나 AI의 판단을 최종 근거로 삼지 말고, **반드시 `ip a`, `ping`, `curl`, `nmap` 같은 실제 동작 테스트로 검증**해야 함.
  - 설정이 꼬였거나 부분 실행된 VM은 `vagrant up` 대신 `vagrant reload <vm> --provision`으로 네트워크와 프로비저닝을 명시적으로 재적용하는 것이 안전함.
