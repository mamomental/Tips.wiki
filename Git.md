# git branch

브랜치 목록 확인
----
    git branch -a

로컬 브랜치 생성
----
    git checkout -b [branch name]

로컬 브랜치 삭제
----
    git branch -d [branch name]    
    git branch -D [branch name]    #강제삭제    

리모트 브랜치 생성
----
    로컬 브랜치 생성 후   
    git push [remote] [branch name]

리모트 브랜치 가져오기
----
    git checkout -b [local branch name] [remote branch]  

리모트 브랜치 삭제
----
    git push [remote] :[branch name]    
    git remote prune [remote]    #삭제후 리스트에 계속 보일 경우 clean up    


# git branch
commit 취소
----
    git reset HEAD^