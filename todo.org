# Todo
 - add support for `OPT CRE` (append symbol table to listing)
  - symbol.c: hash table with linked list. just have to traverse this and print it when finishing the listing (assemble.c:processFile).
 - add support for easy68k macros
  - ref https://github.com/scirelli/EASy68K/blob/c72ca3efe6c97a250f8f23d1d0e063f42a017285/src/Edit68Kv5.16.1/MACRO.CPP
  - i bet it ports really easily but it's still a big thing to think about and annoying to test

otherwise both of these should be pretty easy