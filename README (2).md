# 1. git
로컬 저장소

<br>

## 1.1 로컬 저장소 초기화
```bash
git init
```

<br>

## 1.2 로컬 저장소에 원격 저장소 지정
```bash
git remote add origin 
원격저장소주소.git
```

<br>

## 1.3 브랜치 통합
```bash
git branch -M 브랜치명
```
<br>

## 1.4 토큰 등록
1. `.git/config` 파일 열기
2. [remote "origin"] 항목의
	url 값에 토큰과 계정을 추가하여 내용 수정
    1. url = https://본인계정:토큰@github.com/깃허브레포지터리주소.git

<br>

## 1.5 작업 목록에 추가
```bash
git add 작업파일명
git add . 
```

<br>

## 1.6 커밋
```bash
git commit - m "커밋메시지"
```

<br>

## 1.7 깃허브에 배포
```bash
git push -u origin main
```

<br><br>

# 2. git 작업

## 2.1 git 복제
```bash
git clone 레포지터리주소
```

<br>

### 2.1.1 특정 브랜치만 복제하는 경우
```bash
git clone -b 브랜치명 --single-branch 레포지터리주소.git
```

<br>

### 2.1.2 main/dev/design 브랜치가 존재하는 경우
```bash
git clone 레포지터리이름
cd git_github
git checkout dev
git checkout main
git checkout design
git branch -M dev
```

<br>

## 2.2 git fork
github의 해당 레포지터리 안에서 오른쪽 상단의 [fork] 버튼 클릭(다만 본인계정으로 로그인되어 있어야 하며, 자신의 레포지터리는 fork 할 수 없음)

<br>

## 3. git pull
``` bash
git pull origin 브랜치명
git init
git remote add origin 깃허브레포지터리주소.git
git pull 깃허브레포지터리주소.git
```

<br>

# github
원격 저장소


