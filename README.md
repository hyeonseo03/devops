# DevOps

인하공업전문대학 컴퓨터정보공학과 · 2026-2 DevOps 실습 기록

리눅스 기초부터 셸 스크립트, Git 협업, Docker, Docker Compose, 쿠버네티스, GitHub Actions, Argo CD와 모니터링까지 매주 실습한 내용을 주차별 폴더에 정리했다.

## 실습 환경

- Windows + WSL2 (Ubuntu 24.04)
- Git, GitHub CLI
- Ollama + Qwen (`qwen3:0.6b`)
- Docker Desktop
- minikube (`--driver=docker`) + kubectl
- Argo CD, Helm, Prometheus + Grafana (kube-prometheus-stack)

## 주차별 내용

| 주차 | 주제 | 주요 내용 |
|---|---|---|
| 1주차 | 오리엔테이션 | - |
| [2주차](./week02/) | 실습 환경 구축과 버전 관리 기초 | WSL2, 리눅스 명령어, Git 커밋과 브랜치, GitHub 연결 |
| [3주차](./week03/) | 셸 스크립팅 | Ollama 로컬 AI 챗, `start.sh`, 환경 변수 |
| [4주차](./week04/) | 자동화와 협업 / 네트워크 | 백업 스크립트, 브랜치 → PR → Conflict 해결, 포트 충돌 |
| [5주차](./week05/) | Docker | nginx 컨테이너 실행, Issue #3 → PR #4로 실습 관리 |
| [6주차](./week06/) | Dockerfile과 이미지 배포 | 나만의 방명록 `guestbook:v2` 빌드, ghcr.io 배포 |
| [7주차](./week07/) | Docker Compose | web + redis + nginx, healthcheck, `--scale web=3` |
| 8주차 | 중간고사 | - |
| [9주차](./week09/) | 쿠버네티스 첫 배포 | minikube 클러스터, 자가 치유, 방명록 Pod 띄우기 |
| [10주차](./week10/) | Deployment와 Service | YAML 선언형 배포, replicas 5, 로드밸런싱, v1 → v2 롤링 업데이트, 롤백 |
| [11주차](./week11/) | 설정 분리와 상태 점검 | ConfigMap/Secret, Redis 연결, readiness/liveness 프로브, 트러블슈팅 |
| [12주차](./week12/) | 깃허브 액션 (CI) | 린트·테스트·빌드·GHCR 자동 푸시, 빨간X 실험 3종, main 브랜치 보호 |
| [13주차](./week13/) | 깃옵스 (GitOps)와 모니터링 | Argo CD 등록, PR 머지만으로 replicas·롤백·prune·이미지 배포, selfHeal, kubectl top, Grafana 부하 관찰 |
