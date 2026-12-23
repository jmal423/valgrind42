# Valgrind42

A small heap allocation tracker for C exercises on Linux with glibc. It runs the program natively and uses `LD_PRELOAD` to intercept calls to `malloc`, `calloc`, `realloc` and `free`.

![A 13-byte leak from strdup being reported](docs/leak.png)

Memory from `malloc`, `calloc`, `realloc`, `strdup` and `strndup` is tracked. Other libc functions that allocate for you, such as `getline`, are not.

## Try it locally

You need Bash, GCC and Make. From a terminal, run:

```bash
git clone https://github.com/jmal423/valgrind42.git
cd valgrind42
make
bash bin/valgrind ./my_program arg1 arg2
```

Replace `./my_program` with the path to your dynamically linked executable. The wrapper prefers an installed library in `~/.local/lib` over the local build.

## Reading the report

The summary shows tracked allocations still outstanding at exit. The label “definitely lost” does not establish that the memory is unreachable. The tracker cannot distinguish reachable memory from a lost pointer.

This tool does not implement Valgrind Memcheck. It does not check invalid reads or uninitialised values. The wrapper skips options such as `--leak-check=full` without enabling additional analysis. Tracking adds overhead.

## Optional installation

`make install` copies the wrapper to `~/.local/bin/valgrind` and the library to `~/.local/lib/valgrind_lib.so`. Check for existing files first. The wrapper can shadow system Valgrind depending on your PATH. Run `type -a valgrind` to see which executable your shell selects.

## Example output


#### 1. Clean Run (All memory freed):
```text
==12345== Memcheck, a memory error detector (42 Native)
==12345== Command: ./combinations abcd 3
==12345== 
abc
abd
acd
bcd
==12345== 
==12345== HEAP SUMMARY:
==12345==     in use at exit: 0 bytes in 0 blocks
==12345==   total heap usage: 1 allocs, 1 frees, 4 bytes allocated
==12345== 
==12345== All heap blocks were freed -- no leaks are possible
==12345== 
==12345== ERROR SUMMARY: 0 errors from 0 contexts
```

#### 2. Leak Detected:
```text
==12345== Memcheck, a memory error detector (42 Native)
==12345== Command: ./combinations abcd 3
==12345== 
abc
abd
acd
bcd
==12345== 
==12345== HEAP SUMMARY:
==12345==     in use at exit: 4 bytes in 1 blocks
==12345==   total heap usage: 1 allocs, 0 frees, 4 bytes allocated
==12345== 
==12345== LEAK SUMMARY:
==12345==    definitely lost: 4 bytes in 1 blocks
==12345== 
==12345== ERROR SUMMARY: 1 errors from 1 contexts
```

---

## 🗑️ Uninstallation

```bash
make uninstall
```

---

## 📄 License
MIT License.
