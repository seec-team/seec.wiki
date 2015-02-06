Here's the current status of our recording of calls to the C Standard Library. All the functions that are ~~struck out~~ are error-checked and recorded correctly.

## [complex.h](Support-for-complex.h) (all supported)
## [ctype.h](Support-for-ctype.h) (all supported)
## [fenv.h](Support-for-fenv.h) (partial)
## [locale.h](Support-for-locale.h) (all supported)
## [stdatomic.h](Support-for-stdatomic.h) (none)
## [stdio.h](Support-for-stdio.h) (partial)


## stdlib.h (27/36)

### Null-terminated byte strings. (11/11)
* ~~[atof](http://en.cppreference.com/w/c/string/byte/atof)~~
* ~~[atoi](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[atol](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[atoll](http://en.cppreference.com/w/c/string/byte/atoi)~~
* ~~[strtol](http://en.cppreference.com/w/c/string/byte/strtol)~~
* ~~[strtoll](http://en.cppreference.com/w/c/string/byte/strtol)~~
* ~~[strtoul](http://en.cppreference.com/w/c/string/byte/strtoul)~~
* ~~[strtoull](http://en.cppreference.com/w/c/string/byte/strtoul)~~
* ~~[strtof](http://en.cppreference.com/w/c/string/byte/strtof)~~
* ~~[strtod](http://en.cppreference.com/w/c/string/byte/strtod)~~
* ~~[strtold](http://en.cppreference.com/w/c/string/byte/strtold)~~

### Multibyte/wide character conversions. (0/5)
* [mblen](http://en.cppreference.com/w/c/string/multibyte/mblen)
* [mbtowc](http://en.cppreference.com/w/c/string/multibyte/mbtowc)
* [wctomb](http://en.cppreference.com/w/c/string/multibyte/wctomb)
* [mbstowcs](http://en.cppreference.com/w/c/string/multibyte/mbstowcs)
* [wcstombs](http://en.cppreference.com/w/c/string/multibyte/wcstombs)

### Dynamic memory management. (4/4)
* ~~[calloc](http://en.cppreference.com/w/c/memory/calloc)~~
* ~~[free](http://en.cppreference.com/w/c/memory/free)~~
* ~~[malloc](http://en.cppreference.com/w/c/memory/malloc)~~
* ~~[realloc](http://en.cppreference.com/w/c/memory/realloc)~~

### Program termination. (6/6)
* ~~[abort](http://en.cppreference.com/w/c/program/abort)~~
* ~~[exit](http://en.cppreference.com/w/c/program/exit)~~
* ~~[quick_exit](http://en.cppreference.com/w/c/program/quick_exit)~~
* ~~[_Exit](http://en.cppreference.com/w/c/program/_Exit)~~
* ~~[atexit](http://en.cppreference.com/w/c/program/atexit)~~
* ~~[at_quick_exit](http://en.cppreference.com/w/c/program/at_quick_exit)~~

### Communicating with the environment. (2/2)
* ~~[system](http://en.cppreference.com/w/c/program/system)~~
* ~~[getenv](http://en.cppreference.com/w/c/program/getenv)~~ : May need to remove existing state.

### Signals. (0/2)
* [signal](http://en.cppreference.com/w/c/program/signal)
* [raise](http://en.cppreference.com/w/c/program/raise)

### Non-local jumps. (0/2)
* [setjmp](http://en.cppreference.com/w/c/program/setjmp)
* [longjmp](http://en.cppreference.com/w/c/program/longjmp)

### Pseudo-random number generation. (2/2)
* ~~[rand](http://en.cppreference.com/w/c/numeric/random/rand)~~ (no recording needed)
* ~~[srand](http://en.cppreference.com/w/c/numeric/random/srand)~~ (no recording needed)

### Algorithms. (2/2)
* ~~[qsort](http://en.cppreference.com/w/c/algorithm/qsort)~~
* ~~[bsearch](http://en.cppreference.com/w/c/algorithm/bsearch)~~


## string.h (22/22)

### String manipulation. (5/5)
* ~~[strcpy](http://en.cppreference.com/w/c/string/byte/strcpy)~~
* ~~[strncpy](http://en.cppreference.com/w/c/string/byte/strncpy)~~
* ~~[strcat](http://en.cppreference.com/w/c/string/byte/strcat)~~
* ~~[strncat](http://en.cppreference.com/w/c/string/byte/strncat)~~
* ~~[strxfrm](http://en.cppreference.com/w/c/string/byte/strxfrm)~~

### String examination. (11/11)
* ~~[strlen](http://en.cppreference.com/w/c/string/byte/strlen)~~
* ~~[strcmp](http://en.cppreference.com/w/c/string/byte/strcmp)~~
* ~~[strncmp](http://en.cppreference.com/w/c/string/byte/strncmp)~~
* ~~[strcoll](http://en.cppreference.com/w/c/string/byte/strcoll)~~
* ~~[strchr](http://en.cppreference.com/w/c/string/byte/strchr)~~
* ~~[strrchr](http://en.cppreference.com/w/c/string/byte/strrchr)~~
* ~~[strspn](http://en.cppreference.com/w/c/string/byte/strspn)~~
* ~~[strcspn](http://en.cppreference.com/w/c/string/byte/strcspn)~~
* ~~[strpbrk](http://en.cppreference.com/w/c/string/byte/strpbrk)~~
* ~~[strstr](http://en.cppreference.com/w/c/string/byte/strstr)~~
* ~~[strtok](http://en.cppreference.com/w/c/string/byte/strtok)~~

### Character array manipulation. (5/5)
* ~~[memchr](http://en.cppreference.com/w/c/string/byte/memchr)~~
* ~~[memcmp](http://en.cppreference.com/w/c/string/byte/memcmp)~~
* ~~[memcpy](http://en.cppreference.com/w/c/string/byte/memcpy)~~
* ~~[memmove](http://en.cppreference.com/w/c/string/byte/memmove)~~
* ~~[memset](http://en.cppreference.com/w/c/string/byte/memset)~~

### Miscellaneous. (1/1)
* ~~[strerror](http://en.cppreference.com/w/c/string/byte/strerror)~~ : May need to remove existing state.


## time.h (7/7)

### Time manipulation (1/1)
* ~~[time](http://en.cppreference.com/w/c/chrono/time)~~

### Format conversions (6/6)
* ~~[asctime](http://en.cppreference.com/w/c/chrono/asctime)~~
* ~~[ctime](http://en.cppreference.com/w/c/chrono/ctime)~~
* ~~[strftime](http://en.cppreference.com/w/c/chrono/strftime)~~
* ~~[gmtime](http://en.cppreference.com/w/c/chrono/gmtime)~~
* ~~[localtime](http://en.cppreference.com/w/c/chrono/localtime)~~
* ~~[mktime](http://en.cppreference.com/w/c/chrono/mktime)~~


## uchar.h

### Multibyte/wide character conversions.
* [mbrtoc16](http://en.cppreference.com/w/c/string/multibyte/mbrtoc16)
* [c16rtomb](http://en.cppreference.com/w/c/string/multibyte/c16rtomb)
* [mbrtoc32](http://en.cppreference.com/w/c/string/multibyte/mbrtoc32)
* [c32rtomb](http://en.cppreference.com/w/c/string/multibyte/c32rtomb)


## wchar.h

### Multibyte/wide character conversions.
* [mbsinit](http://en.cppreference.com/w/c/string/multibyte/mbsinit)
* [mbrlen](http://en.cppreference.com/w/c/string/multibyte/mbrlen)
* [mbrtowc](http://en.cppreference.com/w/c/string/multibyte/mbrtowc)
* [wcrtomb](http://en.cppreference.com/w/c/string/multibyte/wcrtomb)
* [mbsrtowcs](http://en.cppreference.com/w/c/string/multibyte/mbsrtowcs)
* [wcsrtombs](http://en.cppreference.com/w/c/string/multibyte/wcsrtombs)