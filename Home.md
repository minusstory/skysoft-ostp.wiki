## github process

1. git clone > file edit > git add > git commit > git push
2. git clone > git branch > file edit > git add > git commit > git push (1번 동일 권장)
3. git pull > file edit > git add > git commit > git push
4. git fatch > git merge > git branch > file edit > git add > git commit > git push (3번 동일 권장)
5. github fork > git clone > git branch > file edit > git add > git commit > git push > github full request

## Setting up Git
1. git을 설치한다 [#참고](http://rogerdudler.github.io/git-guide/index.ko.html)
2. git bash를 실행한다.
![excute_git_bash](https://github.com/johwanghee-skysoft/skysoft-ostp/blob/master/images/0.excute_git_bash.jpg?raw=true)
3. git global값을 넣는다. name및 email은 임의로 넣어도 되나 github의 id와 email을 권장한다.[#참고](https://help.github.com/articles/set-up-git/#connecting-over-ssh)
<pre class="command-line">
<span class="command">git config --global user.name "YOUR NAME"</span>
<span class="command">git config --global user.email "YOUR EMAIL ADDRESS"</span>
</pre>
## Setting up SHH
>https를 사용해도 되지만 push시 비밀번호를 입력하는 번거러움을 피하기위해 github에 ssh-key를 등록한다. 이후 예제는 ssh-key등록을 가정하예 작정한다.[#참고](https://help.github.com/articles/generating-ssh-keys/)

- pc에 rsa-key를 생성한다. `git bash`에서 실행하며 `ssh-keygen` 커멘드 입력후 `enter`로 넘어간다.
<pre class="command-line">
<span class="command">ssh-keygen -t rsa -C "your_email@example.com"</span>
</pre>
- rsa-key를 복사한다.아래 커멘드가 안 먹는경우 id_rsa.pub파일을 찾아서 내용을 그대로 복사하면 된다.(windows의 경우 `C:\Users\사용자\.ssh\id_rsa.pub`)
<pre class="command-line">
<span class="command">clip < ~/.ssh/id_rsa.pub</span>
</pre>
- github에 rsa-key를 등록한다(로그인 후 진행)
![set_git_ssh](https://github.com/johwanghee-skysoft/skysoft-ostp/blob/master/images/1.set_git_ssh.jpg?raw=true)

## git clone


## git add

## git commit

## git push

## git branch

## git pull

## git fatch

## git merge

## github fork

## github full request
