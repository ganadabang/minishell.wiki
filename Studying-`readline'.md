Date: Oct 15, 2021
## Readline
### Install Readline
In 42cluseter,
some functions of readline library cannot be used because Xcode is not installed, so it needs to be installed.
```bash
$> brew update
$> brew install readline
```
### Set MANPATH
in 42cluster
#### terminal
```bash
$> vi ~/.zshrc
...

#Add a line  
export MANPATH="manpath:/Users/$(USER)/.brew/Cellar/readline/8.1.1/share/man/"
...

$> source ~/.zshrc 
```

#### <C-d>

Commands for Changing Text
- end-of-file (usually C-d)  
              The  character  indicating  end-of-file  as set, for example, by
              ``stty''.  If this character is read when there are  no  charac-
              ters  on  the  line,  and point is at the beginning of the line,
              Readline interprets it as the end of input and returns EOF.
- delete-char (C-d)  
              Delete the character at point.  If this function is bound to the
              same character as the tty EOF character, as C-d commonly is, see
              above for the effects.

#### Code Example

```c
void	sighandler(int signum)
{
	if (signum != SIGINT)
		return ;
	//write(1, "\n", 1);
	//rl_replace_line("", 1);
	//rl_on_new_line();
	//rl_redisplay();
}

int		main(void)
{
	char	*input;
	char	*shell_prompt[100];

	signal(SIGINT, sighandler);
	while (1)
	{
		snprintf((char *)shell_prompt, \
        		sizeof(shell_prompt), "%s:%s $ ", getenv("USER"), getcwd(NULL, 1024));
		input = readline((const char *)shell_prompt);
		if (input == NULL)
			break ;
		add_history(input);
		free(input);
	}
	return (0);
}

/*input + enter*/
hyeonsok:/Users/hyeonsok/tasks/minishell $ 안녕하세요
/*input + <C-d>*/
hyeonsok:/Users/hyeonsok/tasks/minishell $ 안녕하세요
/*one more <C-d> and <C-c> => cursor point to [h] */
[h]yeonsok:/Users/hyeonsok/tasks/minishell $ 안녕하세요^C
```

### Reference
MAN readline  
[The GNU Readline Library](https://tiswww.case.edu/php/chet/readline/rltop.html)