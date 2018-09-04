## Bash - Hide full path
`export PS1='\u@\h: '`

That results in oli@bert: for my prompt.

If you really want something as minimalist as you ask for, try this:
`export PS1='> '`

You can attach that to the end of your ~/.bashrc file to have it persist between logins.

You can also get creative with some colours. Here's what I use on my servers:
`export PS1='\[\033[0;35m\]\h\[\033[0;33m\] \w\[\033[00m\]: '`

