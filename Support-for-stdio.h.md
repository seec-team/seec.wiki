# Support for `stdio.h`
Functions names that are ~~struck out~~ are not yet supported.

### File access. (5/7)
* [fopen](http://en.cppreference.com/w/c/io/fopen)
* [freopen](http://en.cppreference.com/w/c/io/freopen)
* [fclose](http://en.cppreference.com/w/c/io/fclose)
* [fflush](http://en.cppreference.com/w/c/io/fflush)
* [fwide](http://en.cppreference.com/w/c/io/fwide)
* ~~[setbuf](http://en.cppreference.com/w/c/io/setbuf)~~
* ~~[setvbuf](http://en.cppreference.com/w/c/io/setvbuf)~~

### Direct input/output. (2/2)
* [fread](http://en.cppreference.com/w/c/io/fread)
* [fwrite](http://en.cppreference.com/w/c/io/fwrite)

### Unformatted input/output. (8/11)
* [fgetc](http://en.cppreference.com/w/c/io/fgetc)
* ~~[getc](http://en.cppreference.com/w/c/io/fgetc)~~
* [fgets](http://en.cppreference.com/w/c/io/fgets)
* [fputc](http://en.cppreference.com/w/c/io/fputc)
* ~~[putc](http://en.cppreference.com/w/c/io/fputc)~~
* [fputs](http://en.cppreference.com/w/c/io/fputs)
* [getchar](http://en.cppreference.com/w/c/io/getchar)
* ~~[gets](http://en.cppreference.com/w/c/io/gets)~~
* [putchar](http://en.cppreference.com/w/c/io/putchar)
* [puts](http://en.cppreference.com/w/c/io/puts)
* [ungetc](http://en.cppreference.com/w/c/io/ungetc)

### Formatted input/output. (7/14)
* [scanf](http://en.cppreference.com/w/c/io/fscanf)
* [fscanf](http://en.cppreference.com/w/c/io/fscanf)
* [sscanf](http://en.cppreference.com/w/c/io/sscanf)
* ~~[vscanf](http://en.cppreference.com/w/c/io/vfscanf)~~ : Need va_list inspection.
* ~~[vfscanf](http://en.cppreference.com/w/c/io/vfscanf)~~ : Need va_list inspection.
* ~~[vsscanf](http://en.cppreference.com/w/c/io/vsscanf)~~ : Need va_list inspection.
* [printf](http://en.cppreference.com/w/c/io/fprintf)
* [fprintf](http://en.cppreference.com/w/c/io/fprintf)
* [sprintf](http://en.cppreference.com/w/c/io/fprintf)
* [snprintf](http://en.cppreference.com/w/c/io/fprintf)
* ~~[vprintf](http://en.cppreference.com/w/c/io/vfprintf)~~ : Need va_list inspection.
* ~~[vfprintf](http://en.cppreference.com/w/c/io/vfprintf)~~ : Need va_list inspection.
* ~~[vsprintf](http://en.cppreference.com/w/c/io/vfprintf)~~ : Need va_list inspection.
* ~~[vsnprintf](http://en.cppreference.com/w/c/io/vsnprintf)~~ : Need va_list inspection.

### File positioning. (5/5)
* [ftell](http://en.cppreference.com/w/c/io/ftell)
* [fgetpos](http://en.cppreference.com/w/c/io/fgetpos)
* [fseek](http://en.cppreference.com/w/c/io/fseek)
* [fsetpos](http://en.cppreference.com/w/c/io/fsetpos)
* [rewind](http://en.cppreference.com/w/c/io/rewind)

### Error handling. (4/4)
* [clearerr](http://en.cppreference.com/w/c/io/clearerr)
* [feof](http://en.cppreference.com/w/c/io/feof)
* [ferror](http://en.cppreference.com/w/c/io/ferror)
* [perror](http://en.cppreference.com/w/c/io/perror)

### Operations on files. (3/4)
* [remove](http://en.cppreference.com/w/c/io/remove)
* [rename](http://en.cppreference.com/w/c/io/rename)
* ~~[tmpfile](http://en.cppreference.com/w/c/io/tmpfile)~~
* [tmpnam](http://en.cppreference.com/w/c/io/tmpnam)
