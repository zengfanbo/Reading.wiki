[toc]

# linux 系统编程
##  linux 错误处理函数
``` latex
VA = ImageBase + RVA
```

``` c

#include "apue.h"
#include <errno.h>
#include <stdarg.h>


static void err_doit(int,int,const char *,va_list);


/*
 * Nonfactal error related to a system call
 * Print a message and return.
 */

void err_ret(const char * fmt,...)
{
	va_list 	ap;
	va_start(ap, fmt);

	err_doit(1, errno, fmt, ap);
	va_end(ap);

}

/*
 * Fatal error related to a system call
 * Print a message and terminate.
 */

void err_sys(const char * fmt, ...)
{
	va_list	 	ap;

	va_start(ap, fmt);
	err_doit(1, errno, fmt, ap);

	va_end(ap);


	exit(1);
}


/*
 * Fatal error related a system call
 * Print a message and terminate.
 */

void err_exit(int error, const char * fmt, ...)
{

	va_list 	ap;
	va_start(ap, fmt);

	err_doit(1,error,fmt,ap);
	va_end(ap);

	exit(1);
}

/*
 * Fatal error related to a system call.
 * Print a message, dump core, and terminiate.
 */

void err_dump(const char * fmt, ...)
{
	va_list 	ap;
	va_start(ap, fmt);
	err_doit(1,errno, fmt, ap);
	va_end(ap);
	abort();

	exit(1);
} 

/*
 * Nonfatal error unrelated to a system call.
 * Print a message and return.
 */

void err_msg(const char * fmt, ...)
{
	va_list 	ap;
	va_start(ap, fmt);
	err_doit(0, 0, fmt, ap);
	va_end(ap);
}


/*
 * Fatal error unrelated to a system call
 * Print a message and terminate.
 */

void err_quit(const char * fmt, ...)
{
	va_list		ap;
	va_start(ap, fmt);
	err_doit(0, 0, fmt, ap);
	va_end(ap);

	exit(1);
}

/*
 * Print a message return to caller.
 * Caller specifies "errnoflag".
 */
static void err_doit(int errnoflag, int error, const char * fmt, va_list ap)
{
	char 	buf[MAXLINE];
	vsnprintf(buf, MAXLINE, fmt, ap);

	if (errnoflag)
		snprintf(buf + strlen(buf), MAXLINE - strlen(buf), ": %s",
				strerror(error));
	strcat(buf,"\n");

	fflush(stdout);

	fputs(buf, stderr);
	
	fflush(NULL);
}


```
## UNIX 基础知识

### 文件和目录

#### 文件系统 
UNIX 文件系统是目录和文件组成的一种层次结构，目录的起点称为根，其名字是一个字符 /。目录是一个包含许多目录项的文件，在逻辑上，可以认为每个目录项都包含一个文件名，同事还包含说明该文件属性的信息。文件属性是指文件类型（是普通文件还是目录)、文件大小、文件所有者、文件权限（其他用户能否访问该文件）以及文件最后修改时间等 stat和fstat 函数返回包含所有文件属性的一个信息结构.   

#### 文件名

> 目录的各个名字称为文件名.不能出现文件名中的字符只有斜杠(/)和空操作符(null)。斜杠用来分隔构成路径名，空操作符用来结束一个路径名。
> 创建新目录会自动创建两个文件名：. 和 .. 。


#### 路径名

> 显示一个目录下所有文件名

``` c

// apue.h
#ifndef _APUE_H_
#define _APUE_H_

#include <sys/types.h>
#include <sys/stat.h>
#include <sys/termios.h>
#ifndef TIOCGWINSZ
#define TIOCGWINSZ

#include <sys/ioctl.h>

#endif

#include <stdio.h>
#include <stdlib.h>
#include <stddef.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>


// predefine macro

#define MAXLINE 4096

// error function 

void err_dump(const char *,...);
void err_msg(const char *,...);
void err_quit(const char *,...);
void err_exit(int, const char *,...);
void err_sys(const char *,...);


#endif

```
> 显示文件名函数代码

``` c 
#include "apue.h"
#include <dirent.h>

int
main(int argc,char *argv[])
{
	DIR 		* dp;
	struct dirent 	* dirp;

	if (argc != 2)
		err_quit("usage:ls is directory name");

	if ((dp = opendir(argv[1])) == NULL)
		err_sys("can't open %s",argv[1]);
	while ((dirp = readdir(dp)) != NULL)
		printf("%s\n",dirp->d_name);

	closedir(dp);


	exit(0);
}

```

### 输入和输出 

#### 文件描述符

文件描述符通常是一个小的非负整数，内核用它标识一个特定进程正常访问的文件。当内核打开一个已有文件或者创建一个新文件时，它返回一个文件描述符。在改写文件时，就可以使用它。


#### 标准输入、标准输出和标准出错


按照惯例，每当运行一个新程序时，所有的shell都会为他们打开三个文件描述符：标准输入、标准输出、标准出错。如果像简单命令ls一样没有什么特殊操作，这三个描述符都链向相同终端。大多数shell都提供一种方法，使其中任何一个或所有描述符重新定向到某一个文件。

1. 不用缓冲IO 函数：函数open、read、write、lseek以及close 函数都是提供不含缓冲功能IO。这些函数都使用文件描述符。
2. 头文件**<unistd.h>**及两个常量**STDIN_FILENO** 和 **STDOUT_FILENO** 都是POSIX标准的一部分。
3. 含缓冲IO 函数：fgets 提供读取完整一行，read读取指定字数。

### 程序与进程

#### 程序
1. 程序是存放在磁盘上、处于某个目录中的一个可执行文件。使用exec 函数由内核程序将程序读入存储器，并使其执行。

#### 进程和进程ID

程序的执行实例被称为进程。
UNIX 系统确保每一个进程都有一个唯一的数字标识符，称为进程ID。进程ID都是**非负整数**。

#### 进程控制

进程控制由三个进程控制函数实现。fork、exec、waitpid。

#### 线程和线程ID

1. 一个进程只有一个控制线程thread，同一时刻只执行一组机器指令。对于某些问题，如果不同部分各使用一个控制线程，那么整个问题解决起来就容易得多。
多线程可以充分利用多处理器系统并行。
2. 在一个进程内的所有线程共享同一地址空间、文件描述符、栈和进程相关的属性。
他们能访问同一存储区，所以各线程在访问共享数据时需要采取同步措施避免不一致性。
3. 线程也用ID标识。但是，线程ID只作用于它所属进程。一个进程内的线程ID对于其他进程无意义。在同一个进程内，可以使用线程ID，引用相对应的线程。


### 出错处理

出错定义
``` c
extern int * __errno_location(void);
#define errno (*__errno_location())
```
errno 两条规则
1. 如果没有出错，则其值不会被一个例程清除。因此，仅当函数返回值指明出错时，才检验其值。
2. 任一一个函数不会将errno设置为0.






