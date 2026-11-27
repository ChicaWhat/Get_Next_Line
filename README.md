# get_next_line

*Este proyecto ha sido creado como parte del currículo de 42 por carmegon.*

*This project has been created as part of the 42 curriculum by carmegon.*

---

## 🇪🇸 Español

---

### Descripción

get_next_line es un proyecto de 42 cuyo objetivo es programar una función que devuelva, en cada llamada, la siguiente línea leída de un file descriptor. Sirve para leer archivos o la entrada estándar línea a línea.

El concepto clave del proyecto son las **variables estáticas**: la función lee del file descriptor en bloques de `BUFFER_SIZE` bytes y guarda lo que sobra después del salto de línea en un "stash" estático, para usarlo en la siguiente llamada sin perder datos.

**Características principales:**
- Devuelve la línea leída, incluido el `\n` final, o `NULL` cuando no queda nada por leer o hay un error
- Funciona con cualquier `BUFFER_SIZE` (por defecto, 42)
- Lee tanto de archivos como de la entrada estándar
- **Bonus:** gestiona varios file descriptors a la vez, con un stash estático por cada uno (`stash[OPEN_MAX]`)
- Incluye archivos de prueba: `archivo.txt`, `peque.txt`, `oneline.txt` y `vacio.txt`

**Funcionamiento:**
1. `ft_read_line` lee bloques del file descriptor y los añade al stash hasta encontrar un `\n` o el final del archivo.
2. `ft_extract_line` copia del stash la línea completa que se va a devolver.
3. `ft_update_line` deja en el stash solo lo que queda después de esa línea, para la siguiente llamada.

---

### Instrucciones

**Requisitos del sistema:**
- Sistema operativo Linux o macOS
- Compilador `cc` (`gcc` o `clang`)

El proyecto no tiene `Makefile` porque se entrega como función, no como programa. Para probarla, crea un `main.c` (ver ejemplo abajo) y compila:

**Compilación (parte obligatoria):**
```bash
git clone <url-del-repositorio>
cd Get_Next_Line
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

**Compilación (bonus):**
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl
```

**Ejecución:**
```bash
./gnl
```

Prueba también con valores extremos de `BUFFER_SIZE`, por ejemplo `-D BUFFER_SIZE=1` o `-D BUFFER_SIZE=10000000`.

---

### Ejemplos de uso

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("archivo.txt", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

---

### Recursos

**Documentación oficial:**
- `man 2 read` — lectura de un file descriptor
- `man 2 open` y `man 2 close` — apertura y cierre de archivos
- [Static variables in C (cppreference)](https://en.cppreference.com/w/c/language/storage_duration) — duración de almacenamiento y variables estáticas

**Uso de Inteligencia Artificial:**
Este README se ha redactado con ayuda de IA (Claude, de Anthropic) a partir del código del proyecto.

---
---

## 🇬🇧 English

---

### Description

get_next_line is a 42 project whose goal is to write a function that returns, on each call, the next line read from a file descriptor. It is used to read files or the standard input line by line.

The key concept of the project is **static variables**: the function reads from the file descriptor in blocks of `BUFFER_SIZE` bytes and keeps whatever comes after the newline in a static "stash", so it can be used in the next call without losing data.

**Main features:**
- Returns the line read, including the final `\n`, or `NULL` when there is nothing left to read or an error occurs
- Works with any `BUFFER_SIZE` (42 by default)
- Reads from files and from the standard input
- **Bonus:** handles several file descriptors at the same time, with one static stash per descriptor (`stash[OPEN_MAX]`)
- Includes test files: `archivo.txt`, `peque.txt`, `oneline.txt` and `vacio.txt`

**How it works:**
1. `ft_read_line` reads blocks from the file descriptor and appends them to the stash until it finds a `\n` or the end of the file.
2. `ft_extract_line` copies the full line to return out of the stash.
3. `ft_update_line` keeps in the stash only what comes after that line, for the next call.

---

### Instructions

**System requirements:**
- Linux or macOS operating system
- `cc` compiler (`gcc` or `clang`)

The project has no `Makefile` because it is delivered as a function, not as a program. To test it, create a `main.c` (see the example below) and compile:

**Build (mandatory part):**
```bash
git clone <repository-url>
cd Get_Next_Line
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

**Build (bonus):**
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl
```

**Run:**
```bash
./gnl
```

Also try extreme `BUFFER_SIZE` values, for example `-D BUFFER_SIZE=1` or `-D BUFFER_SIZE=10000000`.

---

### Usage examples

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("archivo.txt", O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

---

### Resources

**Official documentation:**
- `man 2 read` — reading from a file descriptor
- `man 2 open` and `man 2 close` — opening and closing files
- [Static variables in C (cppreference)](https://en.cppreference.com/w/c/language/storage_duration) — storage duration and static variables

**Use of Artificial Intelligence:**
This README was written with the help of AI (Claude by Anthropic), based on the project's code.
