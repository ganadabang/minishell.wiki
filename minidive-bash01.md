<i>minishell 기능 구현에 앞서 [Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/) 중요한 부분 밑줄 그어가며 읽기1</i>

## 2. Definition

- POSIX 

    A family of open system standards based on Unix. Bash is primarily concerned with the Shell and Utilities portion of the <u>posix 1003.1 standard.</u> 

- blank 

    A space or tab character. 

- builtin

    <u>A command that is implemented internally by the shell itself</u>, rather than by an executable program somewhere in the file system. 

- control operator 

    A token that performs a control function. It is a <u>newline or one of the following: ‘||’, ‘&&’, ‘&’, ‘;’, ‘;;’, ‘;&’, ‘;;&’, ‘|’, ‘|&’, ‘(’, or ‘)’.</u> 

- exit status

    The value returned by a command to its caller. <u>The value is restricted to eight bits, so the maximum value is 255.</u> 

- field 

    A unit of text that is the result of one of the shell expansions. After expansion, when executing a command, <u>the resulting fields are used as the command name and arguments.</u> 

- filename

    A string of characters used to identify a file.

- job 

    <u>A set of processes comprising a pipeline</u>, and any processes descended from it, <u>that are all in the same process group.</u> 

- job control 

    A mechanism by which users can selectively stop (suspend) and restart (resume) execution of processes. 

- metacharacter

    <u>A character that, when unquoted, separates words</u>. A metacharacter is a space, tab, newline, or one of the following characters: ‘|’, ‘&’, ‘;’, ‘(’, ‘)’, ‘<’, or ‘>’. 

- name 

    A word consisting solely of letters, numbers, and underscores, and beginning with a letter or underscore. Names are used as shell variables and function names. Also referred to as an identifier. 

- operator

    <u>A control operator or a redirection operator</u>. See Section 3.6 [Redirections], page 35, for a list of redirection operators. <u>Operators contain at least one unquoted metacharacter.</u>

- process group 

    <u>A collection of related processes each having the same process group id</u>. 

- process group ID 

    A unique identifier that represents a process group during its lifetime.

- reserved word

    A word that has a special meaning to the shell. Most reserved words introduce shell flow control constructs, such as for and while. 

- return status 

    <u>A synonym for exit status</u>. signal A mechanism by which a process may be notified by the kernel of an event occurring in the system. 

- special builtin 

    A shell builtin command that has been classified as special by the POSIX standard.

- token

    A sequence of characters is considered a single unit by the shell. It is either <u>a word or an operator.</u> 

- word

    A sequence of characters treated as a unit by the shell. <u>Words may not include unquoted metacharacters.</u>

## 밑줄 모음(모두 중요하지만)
#### POSIX 
posix 1003.1 standard.
#### builtin
A command that is implemented internally by the shell itself
#### control operator
newline or one of the following: ‘||’, ‘&&’, ‘&’, ‘;’, ‘;;’, ‘;&’, ‘;;&’, ‘|’, ‘|&’, ‘(’, or ‘)’
#### exit status
The value is restricted to eight bits, so the maximum value is 255
#### field
the resulting fields are used as the command name and arguments
#### job
A set of processes comprising a pipeline,that are all in the same process group
#### metacharacter
A character that, when unquoted, separates words : ‘|’, ‘&’, ‘;’, ‘(’, ‘)’, ‘<’, or ‘>’.
#### operator
A control operator or a redirection operator, Operators contain at least one unquoted metacharacter.
#### return status
A synonym for exit status
#### token
a word or an operator
#### word
Words may not include unquoted metacharacters.
 


## 구조도 그리기
![](https://images.velog.io/images/ganadabang/post/edd69e7b-948c-4084-b80d-84f6e87a009a/Blank%20diagram%20(1).png)

![](https://images.velog.io/images/ganadabang/post/59b09e9a-a6bb-4b9b-96c1-62dd35ae3adc/Blank%20diagram%20-%20Page%201%20(1).png)


<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br /><br>Created by [ganadabang](https://github.com/ganadabang)</br>

These images are licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.

## 구조도-프로토 타입
![](https://images.velog.io/images/ganadabang/post/cd8b4798-78c7-4ae0-ab68-03509d2c15fc/mush00.png)
![](https://images.velog.io/images/ganadabang/post/a35ba5dc-dcf5-477d-8578-9d6658ea1c6a/mush01.png)
![](https://images.velog.io/images/ganadabang/post/814673a1-138c-430d-9287-a0150bda1037/mush02.png)

## 파싱 아이디어

#### 파싱 흐름
1. blank(space, tab)단위로 token을 차례대로 분리
2. foreach if isoper(token) == true then oper else word
3. operator -> control? redirection?
4. word -> cmd? args?
5. word -> double quoting이 있다면 double quote 단위로 expansion 후 join

#### 에러 처리
1. 대부분의 경우 operator의 전후로 word가 있어야 함 없는 경우 신택스 에러(예외: `;' ... 등?)


## Reference
[GNU Bash manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/)