# CEBqwer의 DevOps 방명록

Flask 방명록을 Docker로 실행하고 Redis를 연결한 뒤, GitHub Actions와 Argo CD를 통해 Kubernetes에 배포한 프로젝트입니다.

## 배포 흐름

1. GitHub Actions가 PR에서 Ruff 검사, Flask 테스트 2개, 컨테이너 이미지 빌드를 실행합니다.
2. 코드 PR을 `main`에 머지하면 `linux/amd64`와 `linux/arm64` 이미지를 빌드해 GHCR에 커밋 해시 태그로 게시합니다.
3. 배포 PR에서 Deployment의 이미지 태그를 변경하면 Argo CD가 `main`의 `project/guestbook/k8s`를 동기화합니다.

## 실행 방법

아래 명령은 저장소 루트에서 실행합니다. Docker Desktop을 먼저 실행합니다.

### Docker Compose

```bash
cd project/guestbook
nano .env
docker compose up -d --build
```

`.env`에 `REDIS_PASSWORD=실습용_비밀번호`를 저장합니다. 실행 후 브라우저에서 `http://localhost:8081`을 엽니다. 실습이 끝나면 `docker compose down`으로 종료합니다.

### Minikube와 Argo CD

```bash
minikube start --driver=docker
kubectl create namespace guestbook-project
cp project/guestbook/k8s/secret.yaml.example project/guestbook/k8s/secret.yaml
nano project/guestbook/k8s/secret.yaml
```

`secret.yaml`의 `REPLACE_ME`를 실습용 비밀번호로 변경합니다. 앱 제목, 테마 색, Redis 주소는 `configmap.yaml`에 있고, Redis 비밀번호는 로컬 `secret.yaml`에 둡니다.

Argo CD가 설치된 Minikube에서 아래를 실행합니다. 네임스페이스가 이미 있으면 생성 단계를 건너뜁니다.

```bash
kubectl -n guestbook-project apply -f project/guestbook/k8s/secret.yaml
kubectl apply -f project/argocd-application.yaml
kubectl -n argocd get application guestbook-project
minikube service guestbook -n guestbook-project --url
```

Argo CD에서 `Synced / Healthy`를 확인하고, 마지막 명령이 출력한 주소로 방명록을 엽니다.

## 실습 결과

| 항목 | 결과 |
| --- | --- |
| 제목 설정 | `CEBqwer의 DevOps 방명록` |
| Pod 수 | 2개에서 3개로 변경 |
| NodePort | `30082`에서 `30081`로 변경 |
| 테마 | ConfigMap으로 초록색에서 보라색(`#7c3aed`)으로 변경 |
| Probe | liveness 경로를 `/devops`로 바꿔 실패를 재현하고 `/healthz`로 복구 |
| GitOps 배포 | Pod 3개에 `ghcr.io/cebqwer/guestbook-project:287cab9` 반영. 브라우저에서 `GitOps로 업데이트한 방명록` 문구와 `저장소: Redis` 확인 |

## 트러블슈팅

- **GHCR 업로드 권한 오류** — 이미지 빌드는 완료됐지만 푸시가 거부됐습니다. 토큰의 패키지 쓰기 권한을 확인하고 GHCR에 다시 로그인한 뒤 게시에 성공했습니다.
- **Minikube의 `ImagePullBackOff`** — GHCR 패키지 공개 설정을 확인하고 배포를 재시도한 뒤 방명록 Pod가 실행되는 것을 확인했습니다.
- **방명록 Pod `0/3`** — 방명록의 `/healthz`는 `200`이었지만 `/readyz`는 `503`이었습니다. 방명록과 Redis의 상태를 확인하고, 복구 후 Argo CD에서 `Synced / Healthy`를 확인했습니다.
