# 13주차 - 깃옵스 (GitOps)와 모니터링

12주차까지는 CI가 이미지를 GHCR에 올려줘도, 마지막 `kubectl set image`는 내가 손으로 쳤다.
이번 주는 그 마지막 칸을 Argo CD에 맡겼다. Argo CD가 클러스터 안에서 내 GitHub 저장소를 지켜보다가, Git이 바뀌면 클러스터를 Git과 똑같이 맞춘다.
replicas 변경, 손으로 바꾸기, 롤백, 파일 삭제, 새 이미지 배포까지 전부 **kubectl 없이 PR 머지만으로** 해봤다.
그다음 metrics-server, Prometheus, Grafana를 설치해서 부하를 걸고 CPU가 오르는 걸 그래프로 봤다.

- 환경: WSL(Ubuntu), Docker Desktop, minikube (`--driver=docker`)
- Argo CD v3.6.3 (stable), Helm v4.3.2, kube-prometheus-stack

<br>

## 파일 위치

```
devops/
├── argocd-application.yaml     # Argo CD에 "이 Git을 이 클러스터에 맞춰라" 등록 (저장소 루트!)
└── guestbook/k8s/
    └── deployment.yaml         # replicas, image 태그를 여기서만 바꿈
```

`argocd-application.yaml`을 `guestbook/k8s/` 안에 넣으면 Argo CD가 자기 설정까지 관리하게 돼서 루트에 뒀다.

<br>

## 1. Argo CD 설치와 접속

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

Pod 7개가 `ContainerCreating` → `Running`으로 바뀌는 데 1분 정도 걸렸다. `-w`는 바뀔 때마다 줄을 추가로 찍어서, Pod마다 맨 아래 줄만 보면 된다.

다른 터미널에서 `port-forward`로 화면을 연결하고, 초기 비밀번호는 Secret에서 `base64 -d`로 꺼냈다.

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d ; echo
```

`https://localhost:8443`에서 "안전하지 않음" 경고를 넘기고 admin으로 로그인했다. Argo CD가 직접 만든 인증서라서 경고가 뜬다. 아직 등록한 앱이 없어서 비어 있다.

![argocd login](images/01-argocd-login.png)

<br>

## 2. 애플리케이션 등록

```yaml
spec:
  source:
    repoURL: https://github.com/hyeonseo03/devops.git
    targetRevision: main
    path: guestbook/k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true      # Git에서 지우면 클러스터에서도 삭제
      selfHeal: true   # 손으로 바꾸면 Git대로 원복
```

```bash
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd
# guestbook   Synced   Healthy
```

등록하자마자 `Healthy`, `Synced to main (34dac71)`이 떴다. 11주차에 만든 ConfigMap, Service, Deployment, Redis가 전부 그래프로 보인다.

![app synced](images/02-app-synced.png)

**등록하자마자 drift를 하나 잡았다.**
그래프 맨 위 ReplicaSet `guestbook-f7df9c5c6`만 "a few seconds"로 방금 생겨 있었다.
12주차 마지막에 `kubectl set image`로 `b13f150`을 손으로 넣었는데, Git의 `deployment.yaml`에는 계속 `v2`라고 적혀 있었다. Argo CD가 이 차이를 보고 바로 Git대로 `v2`로 되돌린 것이다.

```bash
kubectl get deploy guestbook -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
# ghcr.io/hyeonseo03/guestbook:v2
```

화면이 초록색인 걸 확인하고 나서 등록 설정도 PR #11로 Git에 남겼다.

<br>

## 3. 실습 1 - Git만 바꿔서 replicas 2 → 4

```bash
git switch -c ops/scale-four
sed -i 's/replicas: 2/replicas: 4/' guestbook/k8s/deployment.yaml
git add guestbook/k8s/deployment.yaml && git commit -m "replicas 4"
git push -u origin ops/scale-four
gh pr create --fill && sleep 15 && gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
SCALE_COMMIT=$(git rev-parse HEAD)    # 0a1352b
```

머지하고 바로 `kubectl get po`를 쳤을 땐 2개 그대로였다. Argo CD는 약 3분마다 Git을 확인해서, 조금 뒤에 새 Pod 2개(28초)가 생겼다.

![scale four](images/03-scale-four.png)

Argo CD 화면도 `Synced to main (0a1352b)`, Comment `replicas 4 (#12)`로 바뀌었다. 나는 kubectl을 한 번도 안 쳤다.

![scale four argocd](images/03-scale-four-argocd.png)

<br>

## 4. 실습 2 - 손으로 10개로 바꾸면? (selfHeal)

```bash
kubectl scale deployment guestbook --replicas=10
kubectl get pods
kubectl get pods -w
```

```
guestbook-f7df9c5c6-7crzr   0/1   ContainerCreating   0   1s
...                                                         (6개 생성)
guestbook-f7df9c5c6-7crzr   0/1   Terminating         0   1s
...                                                         (1초 만에 6개 전부 Terminating)
```

새로 생긴 6개가 **1초 만에** 전부 `Terminating`이 됐다. Git에는 `replicas: 4`라고 적혀 있어서 selfHeal이 바로 되돌린 것이다.
Git을 확인할 땐 3분 걸렸는데, 클러스터 쪽 변경은 쿠버네티스가 바로 알려줘서 훨씬 빨랐다.
지워지는 Pod가 마지막에 `Error`로 찍혔는데, 종료 신호를 받고 꺼질 때 0이 아닌 코드로 끝나서 그런 거고 앱 문제는 아니었다.

![selfheal](images/04-selfheal.png)

원래 있던 4개만 남았다. Git에 없는 변경은 인정되지 않는다. 바꾸고 싶으면 PR을 올려야 한다.

<br>

## 5. 실습 3 - git revert로 롤백

```bash
git switch -c ops/revert-scale
git revert "$SCALE_COMMIT" --no-edit
git push -u origin ops/revert-scale
gh pr create --fill && sleep 15 && gh pr checks --watch
gh pr merge --squash --delete-branch
```

PR #13 `Revert "replicas 4 (#12)"`을 머지하고 REFRESH를 눌렀더니, 실습 1에서 늘어난 2개가 `Terminating`되고 원래 2개만 남았다.

![revert](images/05-revert.png)

![revert argocd](images/05-revert-argocd.png)

`kubectl rollout undo`는 클러스터만 되돌려서 selfHeal이 다시 Git 상태로 돌려놓는다. 그래서 GitOps에서는 되돌리기도 Git에서 한다. 누가, 언제, 왜 되돌렸는지가 커밋으로 남는다.

<br>

## 6. 실습 4 - prune

`guestbook/k8s/hello.yaml`(ConfigMap)을 추가하는 PR #14를 머지했더니 클러스터에 `hello`가 생겼다.

![prune add](images/06-prune-add.png)

![prune argocd](images/06-prune-argocd.png)

그다음 `git rm`으로 지우는 PR #15를 머지했다. `kubectl delete`는 안 쳤는데 클러스터에서도 사라졌다.

```bash
git rm guestbook/k8s/hello.yaml && git commit -m "hello ConfigMap 삭제"
```

![prune remove](images/06-prune-remove.png)

`prune: true`가 없으면 Git에서 지워도 클러스터에는 남는다. 클러스터에서 뭘 지울 때도 Git에서 지우면 된다.

<br>

## 7. 실습 5 - 새 이미지 배포

### (1) 코드 수정 → CI가 이미지 빌드

`index.html` 제목의 `new`를 `CI/CD`로 바꾸는 PR #16을 머지했다. main에 push되면서 12주차에 만든 워크플로가 이미지를 빌드해 GHCR에 올렸다(1분 11초). 태그는 머지 커밋 앞 7자리 `19a69f1`이다.

```bash
gh run list --limit 1
TAG=$(git rev-parse --short HEAD); echo $TAG    # 19a69f1
```

![image build](images/07-image-build.png)

이미지가 올라가도 Git의 `deployment.yaml`은 아직 `v2`라서 Argo CD 입장에서는 바뀐 게 없다. 그래서 태그를 Git에 직접 적는 PR을 하나 더 올렸다.

### (2) 태그를 Git에 적기 → Argo CD가 배포

```bash
git switch -c ops/image-$TAG
sed -i "s#ghcr.io/hyeonseo03/guestbook:v2#ghcr.io/hyeonseo03/guestbook:$TAG#" guestbook/k8s/deployment.yaml
git commit -am "배포: $TAG" && git push -u origin HEAD && gh pr create --fill
gh pr merge 17 --squash --delete-branch
```

PR #17을 머지하자 새 ReplicaSet `5bc5f6b5f7`의 Pod가 하나씩(37초, 21초) 올라오고, 옛 `f7df9c5c6` Pod는 `Terminating`됐다. 10주차에 본 롤링 업데이트인데 이번엔 `set image`를 안 쳤다.

![image deploy](images/07-image-deploy.png)

브라우저 제목이 "현서의 방명록 v2 (k8s) **CI/CD**"로 바뀌었다. Pod 이름도 새 ReplicaSet(`5bc5f6b5f7-r6nq8`)이다.

![browser cicd](images/08-browser-cicd.png)

내가 한 건 코드 수정 PR, 태그 수정 PR 두 개를 머지한 것뿐이다. 배포 기록은 `배포: 19a69f1 (#17)` 커밋으로 남았다.

<br>

## 8. 모니터링 - kubectl top

```bash
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods
```

![kubectl top](images/09-kubectl-top.png)

| 대상 | CPU | 메모리 | 비교 |
|---|---|---|---|
| minikube 노드 | 412m (2%) | 2186Mi (28%) | 여유 많음 |
| guestbook Pod | 2m | 27Mi | limit 500m / 128Mi (메모리 약 21%) |
| redis | 8m | 8Mi | - |

`2m`은 CPU 1개의 0.2%다. 접속이 없어서 거의 놀고 있다.

<br>

## 9. Prometheus + Grafana, 그리고 부하

```bash
sudo snap install helm --classic
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Dashboards → **Kubernetes / Compute Resources / Pod**에서 namespace `default`, pod `guestbook-5bc5f6b5f7-dg4pv`를 골랐다.
초록 실선이 실제 사용량, 빨간 점선이 requests, 주황 점선이 limits다. 시간은 UTC라서 한국 시간보다 9시간 이르게 나온다.

**부하 전**: CPU 0.0055 (requests의 5.9%), 메모리 28.8 MiB, Throttling 0%

![grafana](images/10-grafana.png)

부하를 걸었다. `load` Pod가 Service 이름으로 첫 화면을 끝없이 요청한다.

```bash
kubectl run load --image=busybox --restart=Never -- \
  sh -c "while true; do wget -q -O /dev/null http://guestbook/; done"
```

**부하 중**: CPU가 빨간 점선(requests 0.1)을 뚫고 0.136까지 올라갔다. requests의 136%, limits의 27%다. Throttling도 0.36%로 살짝 생겼다.
메모리는 29 MiB 그대로였다. 같은 첫 화면만 계속 요청해서 CPU만 바빠진 것 같다.

![load grafana](images/11-load-grafana.png)

`kubectl top`에서도 guestbook 두 Pod가 2m → **93m, 68m**으로 올랐다. Service가 두 Pod에 나눠서 보내서 둘 다 올랐고, 방문 수를 세는 redis도 8m → 26m이 됐다.

![load top](images/11-load.png)

`kubectl delete pod load`로 부하를 지웠더니 CPU가 0.19까지 올랐다가 다시 0.005대로 내려왔다. 산 모양이 한 화면에 다 나온다.

![load after](images/11-load-after-grafana.png)

<br>

## 10. 로그

```bash
kubectl logs -l app=guestbook --tail=5 --prefix
kubectl logs deploy/guestbook --since=5m | tail -5
kubectl logs -l app=guestbook | grep -i error
```

`--prefix`를 붙이니까 줄마다 어느 Pod 로그인지 나온다. 부하를 지운 뒤라 11주차에 건 프로브의 `GET /healthz`, `GET /readyz` 200만 보인다. `grep -i error`는 아무것도 안 나왔다.

![logs](images/12-logs.png)

메트릭은 "무엇이 이상한가", 로그는 "왜 이상한가"를 보는 거라고 이해했다. 로그는 Pod가 지워지면 같이 사라져서 실무에서는 Loki나 ELK에 모은다고 한다.

<br>

## 내 말로 정리하면

- GitOps는 "Git이 곧 진실". 클러스터는 언제나 Git과 같아야 하고, Git에 없는 변경은 Argo CD가 되돌린다.
- Push 방식은 바깥 CI가 클러스터에 접속해야 하는데, Pull 방식은 클러스터 안의 Argo CD가 GitHub로 나가서 가져온다. 내 노트북 minikube는 GitHub 서버에서 들어올 수 없으니 Pull 방식이 맞다.
- `prune`은 Git에서 지운 걸 클러스터에서도 지우고, `selfHeal`은 손으로 바꾼 걸 Git대로 되돌린다.
- CI가 이미지를 올리는 것만으로는 배포가 안 된다. `image:` 태그를 Git에 적어야 Argo CD가 움직인다.

| 실습 | 내가 한 것 | Argo CD가 한 것 |
|---|---|---|
| 등록 | `kubectl apply` 1번 | 12주차에 손으로 넣은 `b13f150` → `v2`로 원복 |
| replicas 4 | PR #12 머지 | Pod 2 → 4 |
| 손으로 10개 | `kubectl scale` | 1초 만에 4개로 원복 |
| 롤백 | `git revert` PR #13 | Pod 4 → 2 |
| prune | 추가 PR #14 / 삭제 PR #15 | ConfigMap 생성 / 삭제 |
| 이미지 배포 | 코드 PR #16, 태그 PR #17 | 롤링 업데이트 |

<br>

## 막혔던 것

**1. minikube가 꺼져 있었음**
`kubectl get pods -n argocd`를 쳤더니 `connection refused`가 줄줄이 나왔다. `minikube status`를 보니 전부 `Stopped`였다. `minikube start --driver=docker`로 켜니까 11주차 Pod랑 Secret이 그대로 남아 있었다.
`secret.yaml`은 Git에 없어서 Argo CD가 만들 수 없는데, 클러스터에 남아 있어서 문제없었다.

**2. `gh pr checks --watch`를 너무 빨리 쳐서 머지 거부 (12주차 4번이랑 같은 실수)**
PR #11을 만들자마자 `--watch`를 쳤더니 `no checks reported`가 나오고 바로 끝났다. 이어서 친 `gh pr merge`는 `the base branch policy prohibits the merge`로 거부됐다. 검사가 시작되기도 전이었다.
그 뒤로는 `gh pr create` 다음에 `sleep 15`를 넣었다. 이미 main으로 넘어온 뒤라서 `gh pr checks 11 --watch`, `gh pr merge 11`처럼 PR 번호를 붙여서 했다.

**3. 머지했는데 Pod 수가 안 바뀜**
실습 1, 3에서 머지 직후에 `kubectl get po`를 치면 그대로였다. 고장이 아니라 Argo CD가 Git을 3분마다 확인해서 그렇다. REFRESH를 누르면 바로 반영됐다.

**4. Grafana가 갑자기 No data, 그리고 엉뚱한 Pod**
부하를 건 직후 그래프가 전부 빨간 삼각형 + No data가 됐다. 새로고침하니까 다시 나왔는데, 위쪽 선택이 `argocd` / `argocd-application-controller-0`으로 바뀌어 있어서 다른 Pod 그래프를 보고 있었다.
그 Pod는 CPU limit이 없어서 Throttling이 No data였다. Throttling은 limit 대비 몇 % 막혔는지라서 limit이 없으면 잴 수가 없다. namespace를 `default`, pod를 guestbook으로 다시 골랐다.

**5. 부하 중 `kubectl top`이 안 됨**
부하를 거는 중에 `kubectl top pods`가 `error: Metrics API not available`로 실패했다.

```bash
kubectl get pods -n kube-system | grep metrics-server
# metrics-server-...   0/1   Running   2 (37s ago)
kubectl get apiservice v1beta1.metrics.k8s.io
# False (MissingEndpoints)
```

metrics-server가 두 번 재시작하는 중이었다. minikube 한 대에 Argo CD, Prometheus, Grafana, 부하까지 돌아서 여유가 없었던 것 같다. 부하를 지우고 1분 뒤에 `1/1`, `True`로 돌아왔다.

**6. 터미널 출력까지 같이 붙여넣음**
명령어를 복사할 때 `jhs@WIN-...$`이랑 `pod "load" deleted ...` 줄까지 같이 붙여넣어서 `syntax error`, `Command 'pod' not found`가 떴다. 명령어 줄만 복사해야 한다.

<br>

## 느낀 점

replicas를 바꿀 때도, 되돌릴 때도, 새 버전을 배포할 때도 kubectl 대신 PR만 머지했는데 클러스터가 알아서 따라와서 신기했다.
특히 `kubectl scale`로 10개를 만들자마자 1초 만에 다시 4개가 된 게 제일 인상 깊었다. 급하게 손으로 고쳐도 Git에 안 적으면 소용없다는 걸 알았다.
12주차에 손으로 넣은 이미지를 Argo CD가 등록하자마자 `v2`로 되돌린 것도, 내가 모르고 만든 drift를 잡아준 거라 의미가 있었다.
모니터링은 부하를 걸었을 때 CPU만 오르고 메모리는 그대로인 게 그래프로 바로 보여서 좋았다. 다만 metrics-server가 죽은 걸 보면 노트북 하나에 다 올리기엔 좀 무거운 것 같다.
