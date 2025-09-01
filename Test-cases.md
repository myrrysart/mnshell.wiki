## List of edge cases

```bash
cat very_big_file | head -n 1
```
```
# f1 f2 f3 all should not have permission so bash checks for the first command
echo hello >f2 | echo test1 | echo world >f1 | echo test2|echo world >f3 | echo test3
bash: f1: Permission denied
bash: f3: Permission denied
test3
bash: f2: Permission denied
```