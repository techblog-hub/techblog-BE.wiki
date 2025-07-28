# Docker Desktop 설치 및 Kubernetes 설정 활성화 필요

<img width="1917" height="1013" alt="스크린샷 2025-07-28 22 18 12" src="https://github.com/user-attachments/assets/ddac3bb6-e859-42ba-89b2-b7fd09d121d2" />

* Docker Desktop을 설치한 후 우측 상단의 톱니바퀴를 클릭한 후 왼쪽 탭 옵션에서 Kubernetes를 클릭한 후 Kubernetes 설정을 활성화합니다.
* Kubernetes가 잘 동작하는지 확인하기 위해 명령어를 CLI로 입력합니다.

```
jwj@jwjui-MacBookPro ~ % kubectl version
Client Version: v1.33.3
Kustomize Version: v5.6.0
Server Version: v1.32.6-eks-931bdca
```

* 위와 같이 나온다면 Kubernetes가 로컬에서 잘 돌아간다는 것을 의미합니다.

# 로컬에서 Kubernetes 파드로 MySQL 띄우는 방법

* 저희 프로젝트의 `.kubernetes` 디렉터리에 보시면 지금은 개발 서버용 쿠버네티스 yml 파일은 존재하지 않으나 로컬에서 사용하시라고 yml 파일을 작성해놓았습니다.
* 이 때, yml이 있는 위치에 직접 이동하셔서 명령어를 치셔야 하며, yml을 실행시키는 순서를 잘 따라야 합니다.

```
$ kubectl apply -f secret-mysql.yml
$ kubectl apply -f configMap-mysql.yml
$ kubectl apply -f deployment-mysql.yml
$ kubectl apply -f service-mysql.yml
```

* 반드시 위와 같은 순서로 설정을 해주셔야 하며 모든 파드가 잘 떠있는지 보려면 `kubectl get pods`로 조회가 가능합니다.
* 위와 같이 설정을 해주신 다음 데이터가 잘 들어갔는지 테스트하기 위해 DB를 연동하실 분도 계실 것 같아서 DB를 IDE에서 연동할 수 있는 방법을 알려드리겠습니다.
* 현재 로컬에서의 DB 정보는 다음과 같습니다.

> DB 이름 : techlog-local<br>
> DB 어드민 : root<br>
> DB 패스워드 : techlog!<br>
> 외부에서 접속 가능한 포트 : 30000(포트포워딩을 통해 3306번으로 연결됨)

<img width="790" height="669" alt="스크린샷 2025-07-28 22 30 45" src="https://github.com/user-attachments/assets/76d13883-7a40-4c3c-ac8f-7f55b8ac179e" />

* 위와 같이 설정해주시면 DB가 연동이 되고 API 호출을 통한 데이터 인입 여부를 보실 수 있게 됩니다.