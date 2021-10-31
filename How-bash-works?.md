## Concerns and Answers

#### 고민
filenames-list를 infile-list, outfile-list로 구성할까?  

#### 테스트

<img src ="https://images.velog.io/images/ganadabang/post/0627f738-c2fb-4624-ac47-6c3f21e28117/image.png" width = 750 />  
  
process(simple command)에서 redirection은 순서대로 처리된다.(덮어 씀)  

#### 구현 아이디어
```
[">", file1, (void *)next] ~ ["<", file2, (void *)next] ~ ... []
```


## 2. quoting, expansion(environment)
#### 고민
quoting, expansion 언제 처리하지?

#### 테스트

<img src ="https://images.velog.io/images/ganadabang/post/df6fbfc2-0091-40b1-8260-0f4d5ea8a10f/image.png" width = 750 />

#### 구현 아이디어
lexer에서 처리해야 하며, quoting, expansion는 word만 취급하므로 token이 operator인지 먼저 확인해야 한다.

## 3. builtin command pipelines
#### 고민
exit | ls 에서 exit는 정말 실행되지 않은걸까?

#### 테스트
Syscall Trace with Instruments(in MacOSX)  
<img src="https://camo.githubusercontent.com/8e338ac9ba9b19297d2683110dd2cd861b81941b0a2eacb780ea8a35a8bab7d4/68747470733a2f2f6d656469612e646973636f72646170702e6e65742f6174746163686d656e74732f3739303630303738343131303831333236342f3930343333393533343731303436303438362f62617368332e322e706e673f77696474683d31373836266865696768743d31363130" width = "750" />  
  
bash manual을 살펴보면 pipelines는 subshell에서 실행된다고 언급하나, '(', ')' 등 control operator를 사용하지 않을 때 subshell이 생성되는 걸 확인할 수 없었다.  
#### 구현 아이디어
builtin command는 홀로 쓰일 때만 fork()하지 않고 실행되게 한다.
  


## Reference

[4.Subshells](https://mug896.github.io/bash-shell/subshells.html)
[별책부록 Subshell](https://mug896.github.io/bash-shell/supplement.html)