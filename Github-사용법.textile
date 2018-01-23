생각날때 마다 github 사용법을 적어보자. 
틀리면 남들이 코멘트 달아 줄까???


1.왜 'pull request' 일까? 
내 레파지토리에 반영하기 위해서 올리는 작업은 push 인데... (from **me** to repository)
다른 사람이 내 레파지토리에 반영해 달라는 요청은 pull request 임 (from another to my **repository**)


redis repository 포크
git clone 으로 해당 프로젝트를 받아옴
git remote add 이름 원래git주소(여기서는 git remote add guoid https://github.com/charsyam/python-guoid.git)
git checkout -b 브랜치이름(git checkout -b issue-110)
코드 수정
git add 수정 파일들
git commit -m “수정내용 #abc”
git push 브랜치이름(git push origin issue-110)
이러면 github 사이트에 branch 에 해당 이름으로 브랜치가 생기므로 여기서 pull request 명령을 눌러주고 내용을 적으면 끝입니다.
git checkout master(or unstable, 메인 브랜치명)
그 뒤로 원래의 사이트에 수정내용이 생기면 다음과 같이 하면 됩니다.

git fetch guoid
git merge guoid/master( or unstable 메인 브랜치명을 적어줌)
git push origin 하면 최종 내용으로 반영이 됩니다.(전 이걸 몰라서 예전에 매번 브랜치를 지웠다는 ㅋㅋㅋ)