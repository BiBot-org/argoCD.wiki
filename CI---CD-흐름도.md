![Screenshot from 2023-06-12 14-36-28](https://github.com/BiBot-org/argoCD/assets/36991763/669357f5-53f1-4d12-9bc8-825b1cd541f9)


개발자가 Git Backend Repo에 PR하면 ->

Webhook으로 Jenkins에서 테스트와 빌드 ->

빌드가 완료되면 DockerHub와 Helm Repo 업데이트 ->

Helm Repo가 업데이트 되면 ArgoCD가 Patch해서 변경사항 반영 ->

DockerHub에서 변경된 이미지를 Kubernetes에서 pod로 download