




## branch 종류
- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치
![](https://images.velog.io/images/6v6/post/f60b9d81-c9c6-4940-a803-6cb249e09158/image.png)



### Main branch

#### 1. Master Branch
- **제품으로 출시될 수 있는 브랜치**
- 배포(Release) 이력을 관리하기 위해 사용

#### 2. Develop Branch
- **다음 출시 버전을 개발하는 브랜치**
- Develop branch를 기반으로 개발
- 기능 개발을 위한 브랜치들을 병합하기 위해 사용
- 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태라면 develop 브랜치를 ‘master’ 브랜치에 병합(merge)한다.
![](https://images.velog.io/images/6v6/post/2efe4762-b1cc-4f5b-af61-5ae53544f0a2/image.png)

### Feature branch
- **기능을 개발하는 브랜치**
- develop 브랜치에서 분기
- develop 브랜치로 merge
- master, develop, release-(RB_), hotfix- 제외한 어떤한 이름도 가능
- feature/기능요약 형식추천 $\Rightarrow$ feature/login

#### 작업 방법
![](https://images.velog.io/images/6v6/post/53d40411-6d53-4aac-bac0-bbb3a1af6496/image.png)
1. 개발이 완료되면 ‘develop’ 브랜치로 병합(merge)하여 다른 사람들과 공유한다.
2. ‘develop’ 브랜치에서 새로운 기능에 대한 feature 브랜치를 분기한다.
3. 새로운 기능에 대한 작업 수행한다.
4. 작업이 끝나면 ‘develop’ 브랜치로 병합(merge)한다.
5. 더 이상 필요하지 않은 feature 브랜치는 삭제한다.
6. 새로운 기능에 대한 ‘feature’ 브랜치를 중앙 원격 저장소에 올린다.(push)
~~~ git
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop
~~~
``--no-ff 플래그`` :: 새로운 커밋 객체를 만들어 ‘develop’ 브랜치에 merge 한다.
$\Rightarrow$ 이것은 ‘feature’ 브랜치에 존재하는 커밋 이력을 모두 합쳐서 하나의 새로운 커밋 객체를 만들어 ‘develop’ 브랜치로 merge하는 것이다.
![](https://images.velog.io/images/6v6/post/00985fca-1b95-4552-aae0-77976fabb03c/image.png)


### Release Branch
- **이번 출시 버전을 준비하는 브랜치**
- develop 브랜치에서 분기
- develop 브랜치와 master 브랜치로 merge
- 브랜치 이름은 release-(RB_)*  $\Rightarrow$ release-1.2
- 버그를 수정하거나 새로운 기능을 포함한 상태로 모든 기능이 정상적으로 동작하는지 확인
- Release를 위한 최종적인 버그 수정 등의 개발을 수행한다. 

배포 가능한 상태가 되면 'master' 브랜치로 병합시키고, 병합한 커밋에 Release 번호 태그를 추가한다.
~~~
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2
~~~

Release 브랜치에서 기능을 점검하며 발견한 버그 수정 사항은 'develop' 브랜치에도 적용해 주어야 한다. 그러므로 배포 완료 후 'develop' 브랜치에 대해서도 병합 작업을 수행한다.


### Hotfix branch
- master 브랜치에서 분기
- develop 브랜치와 master 브랜치로 merge
- 브랜치 이름은 hotfix-* $\Rightarrow$ release-1.2.1
- 배포한 버전에 긴급하게 수정을 해야 할 필요가 있을 경우, 분기하는 브랜치

'develop' 브랜치에서 개발을 한창 진행하고 있는 도중에 이전에 배포한 소스코드에 아주 큰 버그가 발견된 경우 문제가 되는 부분을 빠르게 수정해서 안정적으로 다시 배포해야 한다. 
'develop' 브랜치에서 문제가 되는 부분을 수정하여 배포 가능한 버전을 만들기에는 시간도 많이 소요되고 안정성을 보장하기도 어려우므로 바로 배포가 가능한 'master' 브랜치에서 직접 브랜치를 만들어 필요한 부분 만을 수정한 후 다시 'master'브랜치에 병합하여 이를 배포해야 하는 것이다.

이 때 만든 핫픽스 브랜치에서의 변경 사항은 'develop' 브랜치에도 병합하여 문제가 되는 부분을 처리해 준다.
![](https://images.velog.io/images/6v6/post/5b2b70de-b3ea-4149-8875-c11cd033288d/image.png)


### 참고
https://techblog.woowahan.com/2553/
https://gmlwjd9405.github.io/2017/10/27/how-to-collaborate-on-GitHub-1.html
https://mylko72.gitbooks.io/git/content/branch/branch_type.html
https://nvie.com/files/Git-branching-model.pdf