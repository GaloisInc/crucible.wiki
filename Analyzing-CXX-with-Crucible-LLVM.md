Here are some things to consider when using Crucible-LLVM to analyze C++ code:

- Some parts of the C++ standard library (notably, `iostream`) use global
  variables that are initialized in functions that run before `main`, which
  Crucible [doesn't automatically set up](https://github.com/GaloisInc/crucible/issues/153).
- C++ code often uses templates, which are expanded to code that is included
  in the LLVM module. This is nice, because it doesn't result in more external
  functions that require overrides. However, it results in much larger LLVM modules,
  and the code the templates expand to can contain fishy / probably-not-defined
  behavior.
- Virtual method dispatch won't work for objects with a non-concrete type
  (Crucible can't mux fuction pointers). See
  [this issue](https://github.com/GaloisInc/crucible/issues/10), as well as a
  prototype [here](https://github.com/GaloisInc/crucible/pull/615).
- C++ exceptions [are not yet supported](https://github.com/GaloisInc/crucible/issues/296).
- Compiling programs with `-fno-threadsafe-statics` avoids some unnecessary
  inclusion of `pthreads` material.
- You will have to compile `libc++` (or another C++ standard library) to
  bitcode and link it with your application with `llvm-link` (or use Crux-LLVM,
  which does this for you). See also
  [this issue](https://github.com/GaloisInc/crucible/issues/824).

There are a few assorted tips about C++ [on the SAW wiki](https://github.com/GaloisInc/saw-script/wiki/CXX-and-SAW).