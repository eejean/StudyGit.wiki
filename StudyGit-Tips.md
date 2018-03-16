Welcome to the StudyGit wiki!

* git checkout -b jchen/test // create a feature branch
* vi test.java // make your change
* git add test.java // let git track test.java
* git commit -m 'add test.java' // check in your change

* git remote add origin git@github.com:youname/Test.git //连接远程仓库并建了一个名叫：origin的别名

* git push   // push master to origin (local to remote)
* git push origin jchen/test:master  // push jchen/test:master to origin
* git push origin :jchen/test  
* git push origin :Algorithm // delete branch Algorithm on github

* git pull origin master // pull the change from remote to local

* git rm -rf SortMethods/  // must use ‘git rm’ to remove files or directories

* git reset --hard HEAD // revert to previous git commit

