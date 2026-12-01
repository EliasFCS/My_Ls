<p align="center">
<img src="./Readme_assets/Banner.svg" alt= "Banner" width="100%" height="auto" />
</p>

<br />

<div align="center">
  <a href="https://code.visualstudio.com/docs/cpp/config-mingw" target="_blank" rel="noopener">
    <img src="./Readme_assets/MakeFileBadge.svg" alt="Makefile Badge" width="180" height="35" />
  </a>
  &nbsp;&nbsp;
  <a href="https://koor.fr" target="_blank" rel="noopener">
    <img src="./Readme_assets/HeaderCBadge.svg" alt="Header C Badge" width="180" height="35" />
  </a>
  &nbsp;&nbsp;
  <a href="https://koor.fr" target="_blank" rel="noopener">
    <img src="./Readme_assets/CBadge.svg" alt="Language C Badge" width="180" height="35" />
  </a>
  &nbsp;&nbsp;
  <a href="https://learn.microsoft.com/fr-fr/windows/wsl/install" target="_blank" rel="noopener">
    <img src="./Readme_assets/WSLBadge.svg" alt="WSL Badge" width="180" height="35" />
  </a>
</div>


<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

# Ls

<br />

<img src="./Readme_assets/ReadmeRessource.jpg" alt="Description" width="200" align="center">

<br/>

*"Picture of a list"*

</div>

<br />
<br />

<div align="center">

## {🗂️}\ Summary

<br />

<h3>
  <a href="#context" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Context</kbd>
  </a>
</h3>


<br />

<h3>
  <a href="#guide" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Guide</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#more-information" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">More Information</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#download" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Download</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#future" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Future</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#credits" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Credits</kbd>
  </a>
</h3>

<br />
<br />

> Clickable Buttons !

</div>

<br />
<br />


<div align="center">

<h2 id="context">{📚}\ Context</h2>

</div>

<br />

> ---
>
> The objective of this project is to **recreate a simplified version of the Unix `ls` command**, using the **C programming language** and a restricted set of system functions.
>
> The original **`ls` command** is used to **list directory contents** and display information about files and directories. It is an essential Unix utility that allows users to inspect the filesystem directly from a terminal.
>
> However, the project specifications require a custom implementation named **`my_ls`**, reproducing the essential behaviour of `ls` while respecting strict technical constraints.
>
> The program must support two optional flags:
>
> * **`-a`**: Displays all entries, including hidden files whose names begin with a dot (`.`).
>
> * **`-t`**: Sorts entries according to their modification time, with the most recently modified entries displayed first.
>
> The implementation must also handle **file operands**, **directory operands**, **entry filtering**, **sorting**, and **filesystem metadata**.
>
> To meet these requirements, I chose to develop the project in **C**, using low-level directory operations and filesystem system calls.
>
> The main objective is not simply to display filenames. It is to understand how a command-line utility interacts with the filesystem, how directory entries are retrieved, and how file metadata can be used to organize the output.
>
> ---

<br />

<div align="center">

<img src="./Readme_assets/ReadmeRessource1.jpg" alt="C Logo" width="200" align="center">

<br />

*"Language C Logo"*


<br />
<br />

<h2 id="guide">{📖}\ Guide</h2>

</div>

<br />

> <a href="https://docs.getbifrost.ai/deployment-guides/how-to/install-make" target="_blank" rel="noopener">
>  <img src="./Readme_assets/MakeFileBadge.svg" alt="Makefile Badge" width="250" height="50" />
> </a>
> <br>
> <br>
> 
> First, I created a **`Makefile`** to compile the project using **`gcc`** with strict compiler options (**`-Wall -Wextra -Werror`**).
>
> These flags enable compiler warnings and treat every warning as an error. This helps detect potential problems during development and ensures that the project follows the required compilation standards.
>
> The Makefile is responsible for compiling the source files, generating the object files, and creating the final **`my_ls` executable**.
>
> <br>
>
> #### Compilation & Build:
>
> The project uses **`gcc`** to compile the C source files. The following compiler flags are applied:
>
> * **`-Wall`**: Enables a large set of compiler warnings.
>
> * **`-Wextra`**: Enables additional warnings that are not included in `-Wall`.
>
> * **`-Werror`**: Treats compiler warnings as errors.
>
> These options help maintain a clean implementation and make potential issues easier to identify.
>
> <br>
>
> #### Available Rules:
>
> * **`make`**: Compiles the project and generates the **`my_ls`** executable.
>
> <br>
>
> * **`make clean`**: Removes the generated object files (`.o`).
>
> <br>
>
> * **`make fclean`**: Removes object files and the generated executable.
>
> <br>
>
> * **`make re`**: Performs a clean re-compilation of the project.

```Makefile
CC = gcc
NAME = my_ls
CFLAGS = -Wall -Wextra -Werror -D_DEFAULT_SOURCE

SRCS = main.c my_ls.c
OBJS = $(SRCS:.c=.o)

all: $(NAME)

$(NAME): $(OBJS)
	$(CC) $(CFLAGS) $(OBJS) -o $(NAME)

%.o: %.c header.h
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS)

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re
```

<br />
<br />
<br />
<br />

> <a href="https://koor.fr/C/Tutorial/Qualificateurs.wp" target="_blank" rel="noopener">
>  <img src="./Readme_assets/HeaderCBadge.svg" alt="Header C Badge" width="150" height="50" />
> </a>
> <br>
> <br>
> 
> Next, I created a **custom header file (`header.h`)** to centralize the declarations and data structures shared by the project.
>
> This file contains the required system headers, the feature-test macro configuration, and the two main structures used to store filesystem information.
>
> #### Standard Libraries:
>
> * **`<dirent.h>`**: Provides directory-handling structures and functions such as `DIR`, `struct dirent`, `opendir()`, `readdir()`, and `closedir()`.
>
> * **`<stdio.h>`**: Provides standard input/output functions, including `printf()`.
>
> * **`<stdlib.h>`**: Provides memory management functions such as `malloc()` and `free()`.
>
> * **`<sys/stat.h>`**: Provides `struct stat`, `stat()`, `lstat()`, and the `S_ISDIR()` macro used to identify directories.
>
> * **`<sys/types.h>`**: Defines system data types used by filesystem operations.
>
> * **`<time.h>`**: Provides the `time_t` type used to store modification timestamps.
>
> #### Main Structures:
>
> **`t_file`**
>
> This structure represents an entry retrieved from a directory.
>
> * **`name`**: Stores the entry's filename.
> * **`sec`**: Stores the seconds component of its modification timestamp.
> * **`nsec`**: Stores the nanoseconds component of its modification timestamp.
>
> **`t_operand`**
>
> This structure represents a command-line operand supplied by the user.
>
> * **`name`**: Stores the operand path.
> * **`is_dir`**: Indicates whether the operand is a directory.
> * **`sec`**: Stores its modification time in seconds.
> * **`nsec`**: Stores its nanosecond component.
>
> #### Platform Compatibility:
>
> The header also includes a conditional definition for **`st_mtim`** on macOS.
>
> On Apple systems, the modification timestamp field is exposed through **`st_mtimespec`**. The preprocessor alias allows the same timestamp access syntax to be used in the implementation.
>
> Finally, the header declares **`my_ls()`**, the main function responsible for coordinating the listing process.

> [!NOTE]
> Keeping shared declarations inside **`header.h`** avoids repeating structures and function prototypes across source files. It also makes the implementation easier to maintain and understand.

```c
#ifndef HEADER_H
#define HEADER_H

#ifndef _DEFAULT_SOURCE
#define _DEFAULT_SOURCE
#endif

#include <dirent.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/stat.h>
#ifdef __APPLE__
#define st_mtim st_mtimespec
#endif
#include <sys/types.h>
#include <time.h>

typedef struct s_file
{
    char *name;
    time_t sec;
    long nsec;
} t_file;

typedef struct s_operand
{
    char *name;
    int is_dir;
    time_t sec;
    long nsec;
} t_operand;

void my_ls(int argc, char *argv[]);

#endif
```

<br />
<br />
<br />
<br />

> ---
>
> Finally, I implemented the **core listing logic in C**, focusing on **modularity**, **filesystem operations**, **argument handling**, and **sorting behaviour**.
>
> The program is organized around a main entry point and a set of helper functions responsible for the different stages of the listing process.
>
> ---

<br />
<br />


> <a href="https://koor.fr/C/Tutorial/Index.wp" target="_blank" rel="noopener">
>  <img src="./Readme_assets/CBadge.svg" alt="C Badge" width="250" height="50" />
> </a>
>
> <br />
>
> ### main.c:
>
> This file contains the **main function** of the project. Its responsibility is to provide the program's entry point and pass the command-line arguments to the main implementation.
>
> The **`main()`** function receives two parameters:
>
> * **`argc`**: The number of command-line arguments.
>
> * **`argv`**: The array containing the command-line argument strings.
>
> It then calls **`my_ls()`**, which handles the actual listing operations.
>
> Separating the entry point from the implementation keeps **`main.c`** concise and allows the main logic to remain organized in a dedicated source file.

```c
#include "header.h"

int main(int argc, char *argv[])
{
    my_ls(argc, argv);
    return 0;
}
```

<br />
<br />
<br />
<br />

> <a href="https://koor.fr/C/Tutorial/Index.wp" target="_blank" rel="noopener">
>  <img src="./Readme_assets/CBadge.svg" alt="C Badge" width="250" height="50" />
> </a>
>
> <br />
>
> ### my_ls.c:
> 
> This file contains the **core implementation of `my_ls`**.
>
> It brings together the different operations required to interpret command-line arguments, inspect filesystem entries, classify operands, retrieve modification timestamps, and display the final results.
>
> Rather than placing every operation inside a single function, I divided the implementation into several static helper functions.
>
> This approach keeps the code organized while allowing each operation to have a clearly defined responsibility.
>
> The implementation can be understood through four main stages:

<br />
<br />
<br />

> #### 1. Argument Parsing & String Handling
>
> The first stage is responsible for interpreting the command-line options and preparing the data required by the rest of the program.
>
> The **`parse_args()`** function scans the arguments starting at `argv[1]` and identifies the supported options.
>
> It recognizes:
>
> * **`-a`**: Enables the display of hidden entries.
> * **`-t`**: Enables sorting by modification time.
>
> Both options can be combined in the same argument, for example `-at`.
>
> Once the options have been processed, the function stores the position of the first operand in **`operand_start`**.
>
> The implementation also contains custom string utilities:
>
> * **`my_strlen()`**: Calculates the length of a string.
> * **`my_strcmp()`**: Compares two strings lexicographically.
> * **`my_strdup()`**: Allocates memory and creates a copy of a string.
> * **`join_path()`**: Builds a complete path by combining a directory and an entry name.
>
> These helpers avoid relying on additional string functions and provide the operations needed by the listing process.

```c
static int my_strlen(const char *str)
{
	int	len;

	len = 0;
	if (!str)
		return (0);
	while (str[len] != '\0')
		len++;
	return (len);
}

static int my_strcmp(const char *s1, const char *s2)
{
	size_t	i;

	i = 0;
	while (s1[i] != '\0' && s2[i] != '\0' && s1[i] == s2[i])
		i++;
	return ((unsigned char)s1[i] - (unsigned char)s2[i]);
}

static char	*my_strdup(const char *str)
{
	char *dup;
	int	len;
	int	i;

	len = my_strlen(str);
	dup = malloc((size_t)len + 1);
	if (!dup)
		return (NULL);
	i = 0;
	while (i < len)
	{
		dup[i] = str[i];
		i++;
	}
	dup[i] = '\0';
	return (dup);
}

static char	*join_path(const char *dir, const char *name)
{
	char *path;
	int	len_dir;
	int	len_name;
	int	need_slash;
	int	i;
	int	j;

	len_dir = my_strlen(dir);
	len_name = my_strlen(name);
	need_slash = 0;
	if (len_dir > 0 && dir[len_dir - 1] != '/')
		need_slash = 1;
	path = malloc((size_t)len_dir + (size_t)need_slash + (size_t)len_name + 1);
	if (!path)
		return (NULL);
	i = 0;
	while (i < len_dir)
	{
		path[i] = dir[i];
		i++;
	}
	if (need_slash)
	{
		path[i] = '/';
		i++;
	}
	j = 0;
	while (j < len_name)
	{
		path[i] = name[j];
		i++;
		j++;
	}
	path[i] = '\0';
	return (path);
}

static void parse_args(int argc, char *argv[], int *opt_a, int *opt_t,
    int *operand_start)
{
    int i;
    int j;

    *opt_a = 0;
    *opt_t = 0;
    i = 1;
    while (i < argc && argv[i][0] == '-' && argv[i][1] != '\0')
    {
        j = 1;
        while (argv[i][j] != '\0')
        {
            if (argv[i][j] == 'a')
                *opt_a = 1;
            else if (argv[i][j] == 't')
                *opt_t = 1;
            j++;
        }
        i++;
    }
    *operand_start = i;
}
```

<br />
<br />
<br />

> #### 2. Timestamp Comparison & Sorting
>
> Sorting is one of the most important parts of this implementation.
>
> The project supports two sorting modes:
>
> * **Default mode**: Entries are sorted lexicographically by filename.
> * **`-t` mode**: Entries are sorted by modification time, with the newest entries displayed first.
>
> To achieve accurate chronological sorting, the implementation compares two timestamp components:
>
> * **`sec`**: The seconds component.
> * **`nsec`**: The nanoseconds component.
>
> The **`cmp_mtime_desc()`** function compares these values and returns a result indicating which entry should appear first.
>
> The **`sort_files()`** function then applies a bubble sort to the collected `entries` array.
>
> When two entries have identical timestamps, their filenames are compared using **`my_strcmp()`**. This provides a deterministic alphabetical order for entries with the same modification time.
>
> The same sorting principle is reused by **`sort_operands()`** to organize command-line operands (`file_operands` and `dir_operands`).

```c
static int cmp_mtime_desc(time_t s1, long ns1, time_t s2, long ns2)
{
    if (s1 > s2)
        return -1;
    if (s1 < s2)
        return 1;
    if (ns1 > ns2)
        return -1;
    if (ns1 < ns2)
        return 1;
    return 0;
}

static void sort_files(t_file *files, int count, int opt_t)
{
    int i;
    int j;
    int cmp;
    t_file tmp;

    i = 0;
    while (i < count)
    {
        j = 0;
        while (j + 1 < count - i)
        {
            cmp = 0;
            if (opt_t)
            {
                cmp = cmp_mtime_desc(files[j].sec, files[j].nsec,
                    files[j + 1].sec, files[j + 1].nsec);
                if (cmp == 0)
                    cmp = my_strcmp(files[j].name, files[j + 1].name);
            }
            else
                cmp = my_strcmp(files[j].name, files[j + 1].name);
            if (cmp > 0)
            {
                tmp = files[j];
                files[j] = files[j + 1];
                files[j + 1] = tmp;
            }
            j++;
        }
        i++;
    }
}
```

<br />
<br />
<br />

> #### 3. Directory Reading & Entry Management
>
> The directory-processing stage is responsible for retrieving the entries that must be displayed.
>
> The **`count_entries()`** function first opens the requested directory and counts the entries that satisfy the selected filtering mode.
>
> When **`-a`** is disabled, entries whose names begin with a dot are ignored. When the option is enabled, hidden entries are included.
>
> Once the number of entries is known, **`list_directory()`** allocates an array of `t_file` structures (`entries`) to store the collected information.
>
> The directory is then opened again to retrieve its entries.
>
> For each selected entry, the program:
>
> 1. Duplicates its filename using **`my_strdup()`**.
> 2. Builds its complete path using **`join_path()`**.
> 3. Retrieves its filesystem metadata using **`lstat()`**.
> 4. Stores the seconds and nanoseconds components of its modification time.
>
> The use of **`lstat()`** allows the program to retrieve information about the entry itself, including symbolic links, instead of automatically following them.
>
> After collecting the entries, the directory stream is closed using **`closedir()`**.
>
> The collected entries are then sorted using **`sort_files()`**, synchronized with `total = i;`, and displayed with **`printf()`**, one filename per line.
>
> Finally, **`free_files()`** releases the allocated filenames and the `entries` array itself.
>
> Finally, **`free_files()`** releases the allocated filenames and the array itself.
>
> This stage combines directory traversal, filesystem metadata retrieval, sorting, output, and dynamic memory management.

```c
static void list_directory(const char *path, int opt_a, int opt_t)
{
    DIR *dir;
    struct dirent *entry;
    struct stat st;
    t_file *files;
    char *full;
    int total;
    int i;

    total = count_entries(path, opt_a);
    if (total < 0)
    {
        printf("my_ls: cannot open directory '%s'\n", path);
        return;
    }
    if (total == 0)
        return;
    files = malloc(sizeof(t_file) * (size_t)total);
    if (!files)
        return;
    dir = opendir(path);
    if (!dir)
    {
        free(files);
        return;
    }
    i = 0;
    entry = readdir(dir);
    while (entry != NULL && i < total)
    {
        if (opt_a || entry->d_name[0] != '.')
        {
            files[i].name = my_strdup(entry->d_name);
            full = join_path(path, entry->d_name);
            if (!files[i].name || !full || lstat(full, &st) != 0)
            {
                files[i].sec = 0;
                files[i].nsec = 0;
            }
            else
            {
                files[i].sec = st.st_mtim.tv_sec;
                files[i].nsec = st.st_mtim.tv_nsec;
            }
            free(full);
            if (!files[i].name)
            {
                free_files(files, i);
                closedir(dir);
                return;
            }
            i++;
        }
        entry = readdir(dir);
    }
    closedir(dir);
    sort_files(files, i, opt_t);
    i = 0;
    while (i < total)
    {
        printf("%s\n", files[i].name);
        i++;
    }
    free_files(files, total);
}
```

<br />
<br />
<br />

> #### 4. Operand Classification & Main Execution
>
> The final stage classifies command-line operands and coordinates the overall execution flow of **`my_ls`**.
>
> The **`classify_operands()`** function iterates over each operand starting at `operand_start` and inspects it using **`stat()`** (following symbolic links):
>
> * If `stat()` succeeds and `S_ISDIR(st.st_mode)` is true, the operand is stored in `dir_operands` (`is_dir = 1`) along with its modification timestamp (`st_mtim.tv_sec` and `st_mtim.tv_nsec`).
> * If `stat()` succeeds and the entry is not a directory, it is stored in `file_operands` (`is_dir = 0`) with its modification timestamp.
> * If `stat()` fails, an error message is printed for that operand without interrupting the remaining arguments.
>
> Next, **`my_ls()`** orchestrates the program:
>
> 1. Parses options and locates the first operand via **`parse_args()`**.
> 2. If no operands are provided, lists the current directory (`"."`) directly with **`list_directory()`**.
> 3. Otherwise, allocates `file_operands` and `dir_operands` arrays, classifies operands with **`classify_operands()`**, and sorts both lists independently using **`sort_operands()`** (respecting `-t` and lexicographical order).
> 4. Displays non-directory operands first, then displays each directory operand (prefixing `name:\n` when there is more than one valid operand in total) and lists its contents via **`list_directory()`**.
> 5. Frees the operand arrays before returning.

```c
static void	classify_operands(int argc, char *argv[], int start,
	t_operand *file_operands, int *nd_cnt, t_operand *dir_operands, int *d_cnt)
{
	struct stat	st;
	int	i;

	*nd_cnt = 0;
	*d_cnt = 0;
	i = start;
	while (i < argc)
	{
		if (stat(argv[i], &st) == 0)
		{
			if (S_ISDIR(st.st_mode))
			{
				dir_operands[*d_cnt].name = argv[i];
				dir_operands[*d_cnt].is_dir = 1;
				dir_operands[*d_cnt].sec = st.st_mtim.tv_sec;
				dir_operands[*d_cnt].nsec = st.st_mtim.tv_nsec;
				(*d_cnt)++;
			}
			else
			{
				file_operands[*nd_cnt].name = argv[i];
				file_operands[*nd_cnt].is_dir = 0;
				file_operands[*nd_cnt].sec = st.st_mtim.tv_sec;
				file_operands[*nd_cnt].nsec = st.st_mtim.tv_nsec;
				(*nd_cnt)++;
			}
		}
		else
			printf("my_ls: cannot access '%s': No such file or directory\n",
				argv[i]);
		i++;
	}
}

void	my_ls(int argc, char *argv[])
{
	int opt_a;
	int	opt_t;
	int	start;
	int op_total;
	int	nd_cnt;
	int	d_cnt;
	int	i;
	t_operand	*file_operands;
	t_operand	*dir_operands;

	parse_args(argc, argv, &opt_a, &opt_t, &start);
	op_total = argc - start;
	if (op_total <= 0)
	{
		list_directory(".", opt_a, opt_t);
		return ;
	}
	file_operands = malloc(sizeof(t_operand) * (size_t)op_total);
	dir_operands = malloc(sizeof(t_operand) * (size_t)op_total);
	if (!file_operands || !dir_operands)
	{
		free(file_operands);
		free(dir_operands);
		return ;
	}
	classify_operands(argc, argv, start, file_operands, &nd_cnt,
		dir_operands, &d_cnt);
	sort_operands(file_operands, nd_cnt, opt_t);
	sort_operands(dir_operands, d_cnt, opt_t);
	i = 0;
	while (i < nd_cnt)
	{
		printf("%s\n", file_operands[i].name);
		i++;
	}
	i = 0;
	while (i < d_cnt)
	{
		if (nd_cnt + d_cnt > 1)
			printf("%s:\n", dir_operands[i].name);
		list_directory(dir_operands[i].name, opt_a, opt_t);
		i++;
	}
	free(file_operands);
	free(dir_operands);
}
```

<br />
<br />
<br />
<br />

<div align="center">

<h2 id="more-information">{🗞️}\ More Information</h2>

<em>Technical overview of the main functions, filesystem operations, and sorting logic.</em>

<br />

</div>

> ---
> 
> #### 1. Command-Line Options:
>
> | Option | Description |
> |:---:|:---|
> | **`-a`** | Includes hidden entries whose names begin with a dot (`.`). |
> | **`-t`** | Sorts entries by modification time, newest first. |
>
> <br />
> <br />
>
> #### 2. String Handling:
>
> The implementation uses custom string functions to manage filenames and paths.
>
> | Function | Responsibility |
> |:---:|:---|
> | **`my_strlen()`** | Calculates the length of a string. |
> | **`my_strcmp()`** | Compares two strings lexicographically. |
> | **`my_strdup()`** | Allocates memory and duplicates a string. |
> | **`join_path()`** | Builds a complete filesystem path. |
>
> <br />
> <br />
>
> #### 3. Filesystem Operations:
>
> | Function | Responsibility |
> |:---:|:---|
> | **`opendir()`** | Opens a directory stream. |
> | **`readdir()`** | Retrieves the next directory entry. |
> | **`closedir()`** | Closes an opened directory stream. |
> | **`lstat()`** | Retrieves metadata without following symbolic links. |
>
> <br />
> <br />
>
> #### 4. Timestamp Management:
>
> The implementation stores modification timestamps in two components:
>
> * **`st_mtim.tv_sec`**: Seconds.
> * **`st_mtim.tv_nsec`**: Nanoseconds.
>
> Both components are compared to ensure accurate chronological sorting.
>
> <br />
> <br />
>
> #### 5. Sorting:
>
> The project uses a **Bubble Sort algorithm** to organize directory entries and command-line operands.
>
> | Mode | Primary Criterion | Secondary Criterion |
> |:---:|:---|:---|
> | **Default** | Filename, lexicographically | *None* |
> | **`-t`** | Modification time, newest first | Filename, lexicographically |
>
> <br />
> <br />
>
> #### 6. Memory Management:
>
> Dynamic memory allocation is handled through **`malloc()`** and **`free()`**.
>
> The program allocates memory for duplicated filenames, directory-entry arrays, and operand arrays.
>
> The helper **`free_files()`** releases the filenames and the associated array after directory processing.
>
> <br />
> <br />
>
> #### 7. Output:
>
> The program displays entries using **`printf()`**, with one entry per line.
>
> It does not implement long-format output or additional metadata columns.
> 
> ---

> [!NOTE]
> #### Usage Examples:
>
> <br/>
>
> * **Default listing**: Displays the contents of the current directory.
>
> ```bash
> ./my_ls
> ```
>
> <br/>
>
> * **`-a`**: Includes hidden files in the listing.
>
> ```bash
> ./my_ls -a
> ```
>
> <br/>
>
> * **`-t`**: Sorts entries by modification time, newest first.
>
> ```bash
> ./my_ls -t
> ```
>
> <br/>
>
> * **`-at`**: Displays hidden entries and sorts them by modification time.
>
> ```bash
> ./my_ls -at
> ```
>
> <br/>
>
> * **Indicate** the **list** of the **files** from a **path**.
>
> ```bash
> ./my_ls path
> ```
>
> <br/>
>
> #### Available Rules Recap:
>
> ```bash
> make
> ```
>
> **Compiles the project** and generates the **`my_ls`** executable.
>
> <br/>
>
> ```bash
> make clean
> ```
>
> **Removes object files** (`.o`).
>
> <br/>
>
> ```bash
> make fclean
> ```
>
> **Removes object files** and the generated executable.
>
> <br/>
>
> ```bash
> make re
> ```
>
> Performs a **clean re-compilation**.

<br />
<br />

> [!WARNING]
> **Before executing the program:** Make sure to compile the project first by running the following command in your terminal:
>
> ```bash
> make
> ```

<br />
<br />
<br />

<div align="center">

<h2 id="download">{📥}\ Download</h2>

</div>

<br />

> ---
>
> #### Prerequisites:
> **Make sure** you have **installed** on your **system**:
>
> <br>
> 
> <a href="https://code.visualstudio.com/docs/cpp/config-mingw" target="_blank" rel="noopener">
> <img src="./Readme_assets/GccBadge.svg" alt="GCC Badge" width="80" height="50" />
> </a>
>  ,
> &nbsp;
> <a href="https://docs.getbifrost.ai/deployment-guides/how-to/install-make" target="_blank" rel="noopener">
> <img src="./Readme_assets/MakeFileBadge.svg" alt="Makefile Badge" width="150" height="50" /> 
> </a> 
> &nbsp;
> and 
> &nbsp;
> <a href="https://learn.microsoft.com/fr-fr/windows/wsl/install" target="_blank" rel="noopener">
> <img src="./Readme_assets/WSLBadge.svg" alt="WSL Badge" width="80" height="50" />
> </a>
> (if you use windows).
>
> <br>
> <br>
> <br>
> <br>
> 
> To **compile the project**, run the following terminal command:
>
> ```bash
> make
> ```
>
> <br />
> <br />
>
> To **execute the program**:
>
> ```bash
> ./my_ls
> ```
>
> <br />
> <br />
>
> The project can be downloaded directly from **GitHub**.
>
> ---

<br />
<br />
<br />

| File | Description |
|:---:|:---|
| **Makefile** | Compiles the source files and generates the `my_ls` executable. |
| **header.h** | Contains the required includes, project structures, and function prototypes. |
| **main.c** | Contains the program entry point and calls the main implementation. |
| **my_ls.c** | Contains the main listing logic, including argument handling, operand processing, directory listing, and sorting. |
| **README.md** | Provides project documentation, usage instructions, and technical explanations. |

<br />
<br />

```text
{🗂️}: My_Ls/
|
├── [📁]Readme_assets/
│   └── *All the assets of the "[📖]/README.md"*
|
├── [🧩]/header.h
├── [📄]/main.c
├── [⚙️]/Makefile
├── [📄]/my_ls.c
└── [📖]/README.md
```

<br />
<br />

<div align="center">

```mermaid
flowchart TB
   
    Makefile[Makefile]
    Header[header.h]

    Main[main.c] --> Obj1[main.o]
    Utils[my_ls.c] --> Obj2[my_ls.o]

    Header -.-> Main
    Header -.-> Utils

    Makefile --> Obj1
    Makefile --> Obj2

    Obj1 --> Executable((" my_ls 'Executable'"))
    Obj2 --> Executable

    style Makefile fill:#f5533b,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style Header fill:#a770c9,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style Executable fill:#232323,stroke:#F5F5F0,stroke-width:2px,color:#fff

    style Main fill:#283593,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style Utils fill:#283593,stroke:#F5F5F0,stroke-width:2px,color:#fff

    style Obj1 fill:#455a64,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style Obj2 fill:#455a64,stroke:#F5F5F0,stroke-width:2px,color:#fff
```

*"Project Composition"* 

</div>

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="future">{🌌}\ Future</h2>

</div>

<br />

> ---
>
> **Beyond Basic Listing: Towards a More Complete Filesystem Utility**
>
> The current version of **`my_ls`** provides a foundation for understanding directory handling, filesystem metadata, and command-line utility development in C.
>
> The next step would be to extend the project while preserving its original objective: providing a lightweight and efficient filesystem inspection tool.
>
> Possible improvements include:
>
> * **Extended File Information**: Display additional metadata such as file permissions, ownership, file size, and timestamps.
>
> <br>
>
> * **Recursive Directory Listing**: Introduce an option to explore subdirectories and display their contents recursively.
>
> <br>
>
> * **Additional Sorting Options**: Support sorting by file size, file type, or other filesystem attributes.
>
> <br>
>
> * **Improved Error Handling**: Provide more detailed error messages for inaccessible paths, invalid operands, and filesystem-related failures.
>
> <br>
>
> * **Symbolic Link Handling**: Expand the handling of symbolic links and make their behaviour more explicit.
>
> <br>
>
> * **Testing and Reliability**: Build a larger test suite covering hidden files, multiple operands, timestamp comparisons, empty directories, and filesystem errors.
>
> <br>
>
> **The ultimate goal is to evolve `my_ls` from a simplified directory-listing command into a more complete filesystem inspection utility, while maintaining a clear, modular, and efficient C implementation.** 
>
> ---

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="credits">{📌}\ Credits</h2>

<br />

<p align="center">

<a href="https://github.com/EliasFCS" target="_blank" rel="noopener">
  <img src="./Readme_assets/CreditBadge.svg" alt="EliasFCS Badge" width="450" height="54" />
</a>

</div>