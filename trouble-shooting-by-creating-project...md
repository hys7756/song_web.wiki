웹 서버 공부 좀 해보려구...(늦은 것일 수도 있지만... 늦었다고 생각했을 때가 제일 빠른 것이니..)

github에 계정을 만들고 로컬pc에 웹 프로젝트를 생성하였다.

EclipseEE 설치 후 tomcat 설치 후..
로컬 서버 실행하니 에러가 뜬다.

 org.apache.catalina.LifecycleException: Failed to start component

오잉.. 서버 설정을 제대로 한 것 같은데 머가 문제지? 했는데,
tomcat lib 하위의 servlet-api.jar를 jre\lib\ext 하위에 없기 때문에 
서버를 실행했는데, 해당 프로젝트에서 서버 통신을 할 프로그램이 없어서 발생된 에러인 듯 하다.

(물론 검색해서 찾은 해결책을 토대로 추측한 나의 생각이다)

* servlet 이란?
https://ko.wikipedia.org/wiki/%EC%9E%90%EB%B0%94_%EC%84%9C%EB%B8%94%EB%A6%BF

복붙 후 서버를 돌려보니 잘 톰캣 서버는 잘 실행되었다.
근데 그 다음 문제, 
404 에러가 뜬다.

왜지?
tomcat 디렉토리 하위의 web.xml 파일을 보니,
처음 진입점을 index.html로 선언되어 있던데, 
WEB-INF 하위에 html 파일이 없길래 index.html 파일을 생성해줬다.

그랬더니 잘 뜸..

그 다음!!!!
github 계정에 프로젝트를 올려보려고 하니 자꾸 에러가 뜨더이다 ㅠㅠ

우선 user 정보 셋팅 후, 
 git config user.name 
 git config user.email 

해당 프로젝트로 push 하니, 에러가 났다....
(git hub로 처음 push 시, 관련 url )
https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/


에러 내용인 즉


아마도 기존 master 브랜치에 내가 README.md 파일을 수정해서 에러가 난게 아닌가 싶다.

rebase로 master에 있는 파일을 가져오고 

git pull --rebase rebase master
git push origin master

이거로 푸시함.

드뎌 성공!!!!!

켁.. 왜 아직도 처음 플젝 생성하는게 이렇게 힘든거닝



