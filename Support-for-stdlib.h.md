# Support for `stdlib.h`
Functions names that are ~~struck out~~ are not yet supported.

### Null-terminated byte strings. (11/11)
* [atof](http://en.cppreference.com/w/c/string/byte/atof)
* [atoi](http://en.cppreference.com/w/c/string/byte/atoi)
* [atol](http://en.cppreference.com/w/c/string/byte/atoi)
* [atoll](http://en.cppreference.com/w/c/string/byte/atoi)
* [strtol](http://en.cppreference.com/w/c/string/byte/strtol)
* [strtoll](http://en.cppreference.com/w/c/string/byte/strtol)
* [strtoul](http://en.cppreference.com/w/c/string/byte/strtoul)
* [strtoull](http://en.cppreference.com/w/c/string/byte/strtoul)
* [strtof](http://en.cppreference.com/w/c/string/byte/strtof)
* [strtod](http://en.cppreference.com/w/c/string/byte/strtod)
* [strtold](http://en.cppreference.com/w/c/string/byte/strtold)

### Multibyte/wide character conversions. (0/5)
* ~~[mblen](http://en.cppreference.com/w/c/string/multibyte/mblen)~~
* ~~[mbtowc](http://en.cppreference.com/w/c/string/multibyte/mbtowc)~~
* ~~[wctomb](http://en.cppreference.com/w/c/string/multibyte/wctomb)~~
* ~~[mbstowcs](http://en.cppreference.com/w/c/string/multibyte/mbstowcs)~~
* ~~[wcstombs](http://en.cppreference.com/w/c/string/multibyte/wcstombs)~~

### Dynamic memory management. (4/4)
* [calloc](http://en.cppreference.com/w/c/memory/calloc)
* [free](http://en.cppreference.com/w/c/memory/free)
* [malloc](http://en.cppreference.com/w/c/memory/malloc)
* [realloc](http://en.cppreference.com/w/c/memory/realloc)

### Program termination. (6/6)
* [abort](http://en.cppreference.com/w/c/program/abort)
* [exit](http://en.cppreference.com/w/c/program/exit)
* [quick_exit](http://en.cppreference.com/w/c/program/quick_exit)
* [_Exit](http://en.cppreference.com/w/c/program/_Exit)
* [atexit](http://en.cppreference.com/w/c/program/atexit)
* [at_quick_exit](http://en.cppreference.com/w/c/program/at_quick_exit)

### Communicating with the environment. (2/2)
* [system](http://en.cppreference.com/w/c/program/system)
* [getenv](http://en.cppreference.com/w/c/program/getenv) : May need to remove existing state.

### Signals. (0/2)
* ~~[signal](http://en.cppreference.com/w/c/program/signal)~~
* ~~[raise](http://en.cppreference.com/w/c/program/raise)~~

### Non-local jumps. (0/2)
* ~~[setjmp](http://en.cppreference.com/w/c/program/setjmp)~~
* ~~[longjmp](http://en.cppreference.com/w/c/program/longjmp)~~

### Pseudo-random number generation. (2/2)
* [rand](http://en.cppreference.com/w/c/numeric/random/rand) (no recording needed)
* [srand](http://en.cppreference.com/w/c/numeric/random/srand) (no recording needed)

### Algorithms. (2/2)
* [qsort](http://en.cppreference.com/w/c/algorithm/qsort)
* [bsearch](http://en.cppreference.com/w/c/algorithm/bsearch)
