## List of edge cases

```bash
cat very_big_file | head -n 1
```
```
# bash might be using AST to handle multiple pipes
echo hello >f2 | echo test1 | echo world >f1 | echo test2|echo world >f3 | echo test3
bash: f1: Permission denied
bash: f3: Permission denied
test3
bash: f2: Permission denied
```

The idea here is that cat will open a prompt with a pipe, I say this should be a syntax  error
```
~ [ bash                                                                                                                                                                                                                                                                                     ] 6:33 PM
jyniemit@c2r6p1:~$ cat |
> fhdjheks
fhdjheks: command not found
```
```bash
cat <<eof >M | wc -c
cat Makefile > M | cat <<e | wc -c
echo hi | cat<<e | adskfj

```