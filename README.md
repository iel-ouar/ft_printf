# ft_printf

A C implementation of a subset of `printf`. The build produces a static library, `libftprintf.a`, that can be linked into another program.

## Supported conversions

| Format | Output |
| --- | --- |
| `%c`, `%s` | Character or string |
| `%d`, `%i`, `%u` | Signed or unsigned decimal integer |
| `%x`, `%X` | Lowercase or uppercase hexadecimal |
| `%p` | Pointer address |
| `%%` | Literal percent sign |

[ft_check_type.c](ft_check_type.c) selects a conversion and reads the corresponding argument from the variadic argument list.

## Build and try it

With Make, a C compiler and `ar` installed, save this as `demo.c` beside [ft_printf.h](ft_printf.h).

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Score %d | Hex %X | %s\n", 42, 42u, "done");
    return 0;
}
```

```sh
make
cc -Wall -Wextra -Werror demo.c ./libftprintf.a -o demo
./demo
```

Expected output: `Score 42 | Hex 2A | done`.

Use `make clean` to remove object files or `make fclean` to remove the archive as well.

Part of the 42 Network curriculum at 1337 Coding School.
