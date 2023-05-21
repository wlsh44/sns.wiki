<img width="873" alt="image" src="https://github.com/wlsh44/sns/assets/49276666/a496bb73-b8ce-4bee-b399-354ed67d6302">

### CI/CD 과정

1. main 브랜치에 PR을 합니다.
2. Github Actions의 ci.yml 파일을 이용해 다음과 같은 과정을 거칩니다.
    - gradle을 통해 jar 파일 생성
    - docker hub image build 및 push
3. 이후 main 브랜치에 push가 되면 Github Actions의 cd.yml 파일을 이용해 다음과 같은 과정을 거칩니다.
    - Github Actions Secret으로 등록을 해둔 application-prod.yml 파일 원격 서버에 전송
      - 이 과정을 거치는 이유는 docker hub repository가 public이기 때문에 jar파일에 함께 빌드할 경우 중요 정보가 노출될 수 있다고 판단했기 때문입니다.
    - 원격 서버의 deploy.sh 파일 실행
4. deploy.sh 파일이 실행되면 다음과 같은 과정을 거칩니다.
    - docker hub image pull
    - 현재 실행 중인 서버가 blue인지 green인지 확인
    - 꺼져있는 서버 실행 후 health check를 통해 켜졌는지 확인
    - 서버가 켜졌다면 nginx.conf 파일의 proxy pass 변경
    - nginx reload
    - 이전 서버 종료
