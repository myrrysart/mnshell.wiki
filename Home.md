links to stuff we're learning from/names of books were reading and the important page numbers

### BASH 03 – Command-line Processing
* This link has some good information about how bash processes command line. https://www.linux.org/threads/bash-03-%E2%80%93-command-line-processing.38676/
* The Architecture of bash shell: https://aosabook.org/en/v1/bash.html
* More shell syntax https://pubs.opengroup.org/onlinepubs/009604499/utilities/xcu_chap02.html
* gnu on bash https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#What-is-Bash_003f
* guide https://www.alimnaqvi.com/blog/minishell

### Lexing and parsing
Advance lexing guide in Java, but it's probably applicable in C
https://craftinginterpreters.com/scanning.html

### jump table https://stackoverflow.com/questions/9932212/jump-table-examples-in-c

### Minishell Big Picture
[Shell overall](https://github.com/myrrysart/mnshell/wiki/Shell-overall)

### Abstract Syntax Tree
We're probably not gonna implement this but interesting reading nevertheless https://www.twilio.com/en-us/blog/developers/tutorials/building-blocks/abstract-syntax-trees 


### testing
* Noels test cases https://docs.google.com/document/d/1s4wMZveKFOlRsZxNinlzhRAKeUIjM6l2Ze_XBC2Ge2k/edit?pli=1&tab=t.0


### readline
https://tiswww.case.edu/php/chet/readline/readline.html
https://eli.thegreenplace.net/2016/basics-of-using-the-readline-library/

### repl
* hardcoding an input prompt https://viewsourcecode.org/snaptoken/kilo/02.enteringRawMode.html
* https://www.mkssoftware.com/docs/man5/struct_termios.5.asp

### tcsetattr() function usage in shell environment setting
https://www.ibm.com/docs/en/zos/2.2.0?topic=functions-tcsetattr-set-attributes-terminal

### signals
https://www.codequoi.com/en/sending-and-intercepting-a-signal-in-c/
https://www.golinuxcloud.com/capture-ctrl-c-in-bash/#Example-2_Capture_trap_signal_CtrlC_CtrlZ_Ctrl

### pipes
https://www.youtube.com/watch?v=6xbLgZpOBi8

### heredoc
https://ostechnix.com/bash-heredoc-tutorial/

### memory arena
[own page](https://github.com/myrrysart/mnshell/wiki/memory-arena)


some very advanced stuff
https://nullprogram.com/tags/c/

### justifications
[justification]
mnshell-worktrees/env_tests [ cat /usr/include/linux/binfmts.h                                                                                                                                                                                                                    env_tests ] 11:01 AM
/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */
#ifndef _LINUX_BINFMTS_H
#define _LINUX_BINFMTS_H

#include <linux/capability.h>

struct pt_regs;

/*
 * These are the maximum length and maximum number of strings passed to the
 * execve() system call.  MAX_ARG_STRLEN is essentially random but serves to
 * prevent the kernel from being unduly impacted by misaddressed pointers.
 * MAX_ARG_STRINGS is chosen to fit in a signed 32-bit integer.
 */
#define MAX_ARG_STRLEN (PAGE_SIZE * 32)
#define MAX_ARG_STRINGS 0x7FFFFFFF

/* sizeof(linux_binprm->buf) */
#define BINPRM_BUF_SIZE 256

/* preserve argv0 for the interpreter  */
#define AT_FLAGS_PRESERVE_ARGV0_BIT 0
#define AT_FLAGS_PRESERVE_ARGV0 (1 << AT_FLAGS_PRESERVE_ARGV0_BIT)

#endif /* _LINUX_BINFMTS_H */
mnshell-worktrees/env_tests [ getconf PAGE_SIZE                                                                                                                                                                                                                                   env_tests ] 11:04 AM
4096
mnshell-worktrees/env_tests [ echo "4096 * 32" | bc                                                                                                                                                                                                                               env_tests ] 11:05 AM
131072
mnshell-worktrees/env_tests [                                  