# *NOTICE: This is not  This is not the answer!*

## echo $? | echo $?

<img src = "https://images.velog.io/images/ganadabang/post/4ff217a4-e541-4bd2-aa8d-1354dccc9d2a/image.png" width="750"/>

***무슨 일이 일어난 걸까?***

### 갱신 방식 
bash는 동기화(wait)할 때 
\[sigaction, signal\]을 사용한다 \[1, Vol. 2, ch. 3, wait()\].

이를 염두에 두며 터미널에서 시험을 진행했고,
아래 내용과 같이 결론 지었다.

### $? 갱신 타이밍
1. 부모에서 시그널을 받으면 $?을 마지막 프로세스의 exit status로 갱신한다. (default = 0)
2. subshell에서 동기화 시그널을 받으면 \$?을 1. 처럼 갱신한다. 부모 $?은 영향받지 않는다.
3. 단독으로 쓰인 builtin command라면 fork 없이 되므로 builtin command의 exit status로 갱신한다.

bash와 zsh이 구현방식이 달라서 표준으로 정의된 것 같진 않지만
signal 함수를 사용해 동기화하고 있구나하고 추측할 수 있었다.
<img src = "https://images.velog.io/images/ganadabang/post/68371ffd-c7ce-41bc-b36f-9f1a6af5a0ff/image.png" width="750"/>

<img src = "https://images.velog.io/images/ganadabang/post/275c2d85-1bc6-472a-9cda-936489e77761/IMG_CE65CD4EE2AE-1.jpeg" width="750"/>

<img src = "https://images.velog.io/images/ganadabang/post/dd7a90c4-f171-46fb-8dfb-d7ff94510a93/IMG_2ABF2A3154E5-1.jpeg" width="750"/>

### 추측만 하지말고 Syscall Trace

#### bash3.2
```
bash: vdosvjds: command not found
bash-3.2$ echo $? | echo $?
0
```
<img src = "https://media.discordapp.net/attachments/790600784110813264/904339534710460486/bash3.2.png?width=1786&height=1610" width ="750" />

#### bash5.1
```
bash: vdosvjds: command not found
bash-5.1$ echo $? | echo $?
127
```

<img src = "https://media.discordapp.net/attachments/790600784110813264/904339547092058164/bash5.1.png?width=1786&height=1610" width = "750" />

### 정리

위 기록만 봤을 때 정확하게 추측하기 어려운 부분이 있다. 다만 확실한 것은 위의 추측은 틀렸다는 것. 첫번째 echo $? 프로세스가 종료된 후 두번째 echo $?가 실행된 것이 아닐까? 라는 생각을 했으나 이는 틀린 생각.


bash 3.2 은 두번째 echo %? 를 실행하기 전 $? 값을 갱신하는데 아무래도 두번째 fork 이전 sigprocmask호출 될 때 이지 않을까 싶다.
3.1 갱신 값은 커맨드 구조체 리스트에서 마지막 커맨드 상태 값인데 그 값이 0이라서 출력이 0이되는 것.?
5.1 은 실행 구조는 동일 하나 갱신하는 부분을 일부 고친게 아닐까? 더 찾아보면 답이 나오겠지만 일단 만족하며, 다시 보기로.

구현에 있어 결정적인 부분은 아니지만 많이 궁금했는데 일부 해소되어 기분이 좋았고, instruments 에 대해 알게돼 의미있었다.

### Reference

[1] The Open Group Base Specifications Issue 7, 2018 Edition, IEEE Std 1003.1-2017 , Oct. 24, 2021. [Online]. Available: https://pubs.opengroup.org/onlinepubs/9699919799/