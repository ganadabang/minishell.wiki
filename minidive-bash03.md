작업중....[2021.10.23 21:00]
*minishell 기능 구현에 앞서 [bash manual](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Redirections) 중요한 부분 밑줄 그어가며 읽기3*


## 3.6 Redirection

Before a command is executed, its input and output may be redirected using a special no- tation interpreted by the shell. Redirection allows commands’ file handles to be duplicated, opened, closed, made to refer to different files, and can change the files the command reads from and writes to. Redirection may also be used to modify file handles in the current shell execution environment. <u>The following redirection operators may precede or appear anywhere within a simple command or may follow a command.</u> Redirections are processed <u>in the order they appear, from left to right.</u>

...

In the following descriptions, if the file descriptor number is omitted, and the first character of the redirection operator is <u>‘<’, the redirection refers to the standard input</u> (file descriptor 0). If the first character of the redirection operator is <u>‘>’, the redirection refers to the standard output</u> (file descriptor 1).

The word following the redirection operator in the following descriptions, unless other-wise noted, is subjected to brace expansion, tilde expansion, parameter expansion, command substitution, arithmetic expansion, quote removal, filename expansion, and word splitting. <u>If it expands to more than one word, Bash reports an error.</u>

Note <u>that the order of redirections is significant</u>. For example, the command

ls > dirlist 2>&1
 directs both standard output (file descriptor 1) and standard error (file descriptor 2) to the

file dirlist, while the command ls 2>&1 > dirlist

directs only the standard output to file dirlist, because the standard error was made a copy of the standard output before the standard output was redirected to dirlist.

Bash handles several filenames specially when they are used in redirections, as described in the following table. ...

...

<u>Redirections using file descriptors greater than 9 should be used with care, as they may conflict with file descriptors the shell uses internally.</u>

### 3.6.1 Redirecting Input

Redirection of input causes the file whose name results from the expansion of word to be opened for reading on file descriptor n, <u>or the standard input (file descriptor 0) if n is not specified.</u>

The general format for redirecting input is:

​				***[n]<word***

###  3.6.2 Redirecting Output

Redirection of output causes the file whose name results from the expansion of word to be opened for writing on file descriptor n, or the standard output (file descriptor 1) if n is not specified. <u>If the file does not exist it is created; if it does exist it is truncated to zero size.</u>

The general format for redirecting output is:

​				***[n]>[|]word***

...

### 3.6.3 Appending Redirected Output

Redirection of output in this fashion causes the file whose name results from the expansion of word to be opened for appending on file descriptor n, or the standard output (file descriptor 1) if n is not specified. <u>If the file does not exist it is created.</u>

The general format for appending output is:

​				***[n]>>word***

### 3.6.6 Here Documents

This type of redirection instructs the shell <u>to read input from the current source until a line containing only word (with no trailing blanks) is seen.</u> All of the lines read up to that point are then used as the standard input (or file descriptor n if n is specified) for a command.

The format of here-documents is:

​				***[n]<<[−]word***

​								***here-document***

​				***delimiter***

<u>No parameter and variable expansion, command substitution, arithmetic expansion, or filename expansion is performed on word.</u> If any part of word is quoted, the delimiter is the result of quote removal on word, and the lines in the here-document <u>are not expanded.</u> If word is unquoted, <u>all lines of the here-document are subjected to parameter expansion, command substitution, and arithmetic expansion, the character sequence \newline is ignored, and ‘\’ must be used to quote the characters ‘\’, ‘$’, and ‘‘’</u>

...

After a command has been split into words, if it results in a simple command and an optional list of arguments, the following actions are taken.



## 3.7  Executing Commands

### 3.7.1 Simple Command Expansion

When a simple command is executed, the shell performs the following expansions, assign- ments, and redirections, from left to right, in the following order.

1. The words that the parser has marked as variable assignments (those preceding the command name) and redirections <u>are saved for later processing.</u>
2. T<u>he words that are not variable assignments or redirections are expanded</u> (see Section 3.5 [Shell Expansions], page 22). If any words remain after expansion, <u>the first word is taken to be the name of the command and the remaining words are the arguments.</u>
3. Redirections are performed as described above(seeSection3.6[Redirections],page35).
4. <u>The text after the ‘=’ in each variable assignment undergoes</u> tilde expansion, parameter expansion, command substitution, arithmetic expansion, and quote removal <u>before being assigned to the variable.</u>

If no command name results, the variable assignments affect the current shell environment. Otherwise, the variables are added to the environment of the executed command and do not affect the current shell environment. If any of the assignments attempts to assign a value to a readonly variable, an error occurs, and the command exits with a non-zero status.

If no command name results, redirections are performed, but do not affect the current shell environment. <u>A redirection error causes the command to exit with a non-zero status.</u>

If there is a command name left after expansion, execution proceeds as described below. Otherwise, the command exits. If one of the expansions contained a command substitu- tion, <u>the exit status of the command is the exit status of the last command substitution performed. If there were no command substitutions, the command exits with a status of zero.</u>

### 3.7.2 Command Search and Execution

After a command has been split into words, if it results in a simple command and an optional list of arguments, the following actions are taken.

1. <u>If the command name contains no slashes, the shell attempts to locate it</u>.If there exists a shell function by that name, that function is invoked as described in Section 3.3 [Shell Functions], page 18.
2. If the name does not match a function, <u>the shell searches for it in the list of shell builtins</u>. <u>If a match is found, that builtin is invoked.</u> (분리된 환경 언급 없음)
3. If the name is neither a shell function nor a builtin, and contains no slashes, <u>Bash searches each element of $PATH for a directory containing an executable file by that name</u>. <u>Bash uses a hash table</u> to remember the full pathnames of executable files <u>to avoid multiple PATH searches</u> (see the description of hash in Section 4.1 [Bourne Shell Builtins], page 44). <u>A full search of the directories in $PATH is performed only if the command is not found in the hash table.</u> If the search is unsuccessful, the shell <u>searches for a defined shell function named command_not_found_handle</u>. If that function exists, it is invoked in a separate execution environment with the original command and the original command’s arguments as its arguments, and the function’s exit status becomes the exit status of that subshell. <u>If that function is not defined, the shell prints an error message and returns an **exit status of 127.**</u>
4. <u>If the search is successful, or if the command name contains one or more slashes</u>, the shell executes the named program in a separate execution environment. <u>Argument 0 is set to the name given,</u> and <u>the remaining arguments to the command are set to the arguments supplied, if any.</u>
5. If this execution fails because the file is not in executable format, and the file is not a directory, it is assumed to be a shell script and the shell executes it as described in Section 3.8 [Shell Scripts], page 42.
6. <u>If the command was not begun asynchronously, the shell waits for the command to complete and collects its exit status.</u>

### 3.7.3 Command Execution Environment

The shell has an execution environment, which consists of the following:

- open files inherited by the shell at invocation, as modified by redirections supplied to the exec builtin

- the current working directory as set by cd, pushd, or popd, or inherited by the shell at invocation

- the file creation mode mask as set by umask or inherited from the shell’s parent

- current traps set by trap

- shell parameters that are set by variable assignment or with set or inherited from the shell’s parent in the environment

- shell functions defined during execution or inherited from the shell’s parent in the environment

- options enabled at invocation (either by default or with command-line arguments) or by set

- options enabled by shopt (see Section 4.3.2 [The Shopt Builtin], page 66)

- shell aliases defined with alias (see Section 6.6 [Aliases], page 95)

- various process ids, including those of background jobs (see Section 3.2.4 [Lists], page 9), the value of $$, and the value of $PPID

    When a simple command other than a builtin or shell function is to be executed, it is invoked in a separate execution environment that consists of the following. <u>Unless otherwise noted, the values are inherited from the shell.</u>

    - the shell’s open files, plus any modifications and additions specified by redirections to the command
    - the current working directory
    - the file creation mode mask
    - shell variables and functions marked for export, along with variables exported for the command, passed in the environment (see Section 3.7.4 [Environment], page 41)
    - traps caught by the shell are reset to the values inherited from the shell’s parent, and traps ignored by the shell are ignored

A command invoked in this separate environment cannot affect the shell’s execution environment.

Command substitution, commands grouped with parentheses, and asynchronous com- mands are invoked in a subshell environment that is a duplicate of the shell environment, except that traps caught by the shell are reset to the values that the shell inherited from its parent at invocation. Builtin commands that are invoked as part of a pipeline are also executed in a subshell environment. Changes made to the subshell environment cannot affect the shell’s execution environment.

Subshells spawned to execute command substitutions inherit the value of the -e option from the parent shell. When not in posix mode, Bash clears the -e option in such subshells.

If a command is followed by a ‘&’ and job control is not active, the default standard input for the command is the empty file /dev/null. Otherwise, the invoked command inherits the file descriptors of the calling shell as modified by redirections.

### 3.7.4 Environment

When a program is invoked it is given an array of strings called the environment. This is a list of name-value pairs, of the form name=value.

Bash provides several ways to manipulate the environment. On invocation, the shell scans its own environment and creates a parameter for each name found, automatically marking it for export to child processes. Executed commands inherit the environment. The export and ‘declare -x’ commands allow parameters and functions to be added to and deleted from the environment. If the value of a parameter in the environment is modified, the new value becomes part of the environment, replacing the old. The environment inherited by any executed command consists of the shell’s initial environment, whose values may be modified in the shell, less any pairs removed by the unset and ‘export -n’ commands, plus any additions via the export and ‘declare -x’ commands.

The environment for any simple command or function may be augmented temporarily by prefixing it with parameter assignments, as described in Section 3.4 [Shell Parameters], page 20. These assignment statements affect only the environment seen by that command.

If the -k option is set (see Section 4.3.1 [The Set Builtin], page 62), then all parameter assignments are placed in the environment for a command, not just those that precede the command name.

When Bash invokes an external command, the variable ‘$_’ is set to the full pathname of the command and passed to that command in its environment.

### 3.7.5 Exit Status

The exit status of an executed command is the value <u>returned by the waitpid system call or equivalent function.</u> <u>Exit statuses fall between 0 and 255</u>, though, as explained below, the shell may use values above 125 specially. Exit statuses from shell builtins and compound commands are also limited to this range. Under certain circumstances, the shell will use special values to indicate specific failure modes.

For the shell’s purposes, a command which exits with a zero exit status has succeeded. A non-zero exit status indicates failure. This seemingly counter-intuitive scheme is used so there is one well-defined way to indicate success and a variety of ways to indicate various failure modes. When a command terminates on a <u>fatal signal whose number is N, Bash uses the value 128+N as the exit status.</u>

<u>If a command is not found, the child process created to execute it returns a status of 127. If a command is found but is not executable, the return status is 126.</u>

If a command fails because of an error during expansion or redirection, the exit status is greater than zero.

The exit status is used by the Bash conditional commands (see Section 3.2.5.2 [Con- ditional Constructs], page 11) and some of the list constructs (see Section 3.2.4 [Lists], page 9).

<u>All of the Bash builtins return an exit status of zero if they succeed and a non-zero status on failure,</u> so they may be used by the conditional and list constructs. All builtins return an <u>exit status of 2 to indicate incorrect usage, generally invalid options or missing arguments.</u>



### 3.7.6 Signals

When Bash is interactive, in the absence of any traps, it ignores SIGTERM (so that ‘kill 0’ does not kill an interactive shell), and SIGINT is caught and handled (so that the wait builtin is interruptible). <u>When Bash receives a SIGINT, it breaks out of any executing loops</u>. <u>In all cases, Bash ignores SIGQUIT</u>. If job control is in effect (see Chapter 7 [Job Control], page 108), Bash ignores SIGTTIN, SIGTTOU, and SIGTSTP.

Non-builtin commands started by Bash have signal handlers set to the values inherited by the shell from its parent. When job control is not in effect, asynchronous commands ignore SIGINT and SIGQUIT in addition to these inherited handlers. Commands run as a result of command substitution ignore the keyboard-generated job control signals SIGTTIN, SIGTTOU, and SIGTSTP.

<u>The shell exits by default upon receipt of a SIGHUP.</u> Before exiting, an interactive shell resends the SIGHUP to all jobs, running or stopped. Stopped jobs are sent SIGCONT to ensure that they receive the SIGHUP. To prevent the shell from sending the SIGHUP signal to a particular job, it should be removed from the jobs table with the disown builtin (see Section 7.2 [Job Control Builtins], page 109) or marked to not receive SIGHUP using disown -h.

If the huponexit shell option has been set with shopt (see Section 4.3.2 [The Shopt Builtin], page 66), Bash sends a SIGHUP to all jobs when an interactive login shell exits.

If Bash is waiting for a command to complete and receives a signal for which a trap has been set, the trap will not be executed until the command completes. When Bash is waiting for an asynchronous command via the wait builtin, the reception of a signal for which a trap has been set will cause the wait builtin to return immediately with an exit status greater than 128, immediately after which the trap is executed.