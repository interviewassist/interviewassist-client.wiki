## 작업을 시작할 때 (develop 브랜치에서)
```
git fetch upstream develop
git rebase upstream/develop
```
conflict 없으면
```
git checkout -b feature/[new_feature_name]
```

## 작업을 진행할 때 (서버를 띄우고 빌드 & 테스트 하는 과정)
cmd 창을 열어 MongoDB Server 를 띄워 줍니다.
```
mongod --dbpath [db_path]
```
server의 develop 브랜치의 변경사항을 가져옵니다.
```
git fetch upstream develop
git rebase upstream/develop
```
> client 가 아니라 server의 develop 브랜치라는 점에 주의 하세요

```
npm i
npm run test
```
> test 명령이 정상 실행 됐는데 더 이상 진행이 안 된다면 a를 눌러주세요. 지금까지 통과한 테스트도 모두 포함 해서 다시 테스트 한다는 명령입니다.

모든 test가 통과한 것을 확인하셨다면 express 서버를 띄웁니다
```
npm run dev
```
client 디렉토리로 이동 해서 webpack-dev-server를 띄웁니다.
```
npm run dev
```
개발을 진행합니다.
```
git add .
git commit -m "[commit_message]"
.
.
.
git add .
git commit -m "[commit_message]"
```
## 작업을 마무리할 때
`origin`의 feature 브랜치로 push해 줍니다.
```
git push origin feature/[new_feature_name]
```
github으로 이동해서 `origin`의 feature 브랜치에서 `upstream`의 develop 브랜치로 Pull Request를 날립니다.
> default로 master 브랜치로 merge 하도록 설정 되어 있습니다. 꼭! develop 브랜치로 변경해 주세요

Pull Request가 merge 되면 로컬의 server 디렉토리의 develop 브랜치로 이동해서 `upstream` develop 브랜치의 변경 사항을 가져옵니다.
```
git fetch upstream develop
git rebase upstrea/develop
```

지금 merge 시킨 브랜치 명으로 checkout 합니다.
```
git checkout -b feature/[new_feature_name]
```
client 디렉토리로 이동해서 빌드를 해서 server의 public 디렉토리를 갱신해 줍니다.
```
npm run build
```
server 디렉토리로 이동해서 commit을 한 후 upstream의 develop 브랜치의 변경 사항을 rebase 해줍니다.
```
git add .
git commit -m "[commit_message]"
git fetch upstream develop
git rebase upstream/develop
```
conflict가 발생하면 적절히 수정 후 commit 해 줍니다.
```
git add .
git commit -m "Fix merge conflict"
```
`upstream`의 develop 브랜치에 push 해 줍니다.
```
git push upstream develop
```
`origin`의 develop 브랜치에도 한 번 push 해 줍시다. 이 작업은 필수적이진 않습니다.
필요하다면 -f 옵션을 사용해도 괜찮습니다.
```
git push -f origin develop
``` 
새로운 feature를 개발하시려면 client 의 develop 브랜치로 돌아가서 위 과정을 반복하시면 됩니다.

