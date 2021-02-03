
# Table of Contents

1.  [Under-constrained Symbolic Execution IR&D](#orgffdd9c8)
    1.  [Prior Work: "Under-Constrained Symbolic Execution: Correctness Checking for Real Code"](#org49b8945)
        1.  [Abstract](#org762389b)
        2.  [Limitations of Traditional Symbolic Execution](#orge20f44c)
        3.  [One Function at a Time](#orged06cc7)
        4.  [No Specification Required](#orgb9fb04f)
        5.  [UC-KLEE Works On LLVM Bitcode](#org7dff28e)
        6.  [Why "Underconstrained"? False Positives!](#orgd94402f)
        7.  [Silencing False Positives](#org44ec955)
        8.  [Input Generation with Lazy Initialization](#org9a57fbc)
            1.  [K-bounding](#org4abd412)
            2.  [No Aliasing Nor Cycles](#org74ef46c)
        9.  [Patch Checking](#org7267cf8)
            1.  [Path Pruning](#org3b358d3)
            2.  [Error Uniquing](#org5b509bb)
            3.  [Overriding Macros for Determinism](#org1b0d59b)
            4.  [Must-Fail Bugs](#org33e08fd)
            5.  [Verification](#orgeb39a3b)
            6.  [False Positives](#orgbec5ef8)
        10. [Generalized Checking](#orga11b4ff)
            1.  [Missing Functions, Inline Assembly, and Symbolic Function Pointers](#org8069719)
            2.  [Uninitialized Data Checker](#org09c27a6)
            3.  [User Input Checker](#org8872ad7)
            4.  [Evaluation](#orgbe9bd02)
            5.  [Interesting Point About Byte Order](#org320923e)
        11. [Implementation](#org1e6b325)
            1.  [Object Sizes](#org2ea9fd4)
            2.  [Error Reporting](#orge984819)
            3.  [KLEE Optimizations](#orgc8fbc79)
            4.  [Lazy Constraints](#org4017fdb)
            5.  [Function Pointers](#orgc72f5a9)
    2.  [Design Notes](#org2bcfd55)
        1.  [High-Level Requirements](#orgb5c6098)
        2.  [Initial Design](#org0f3741d)
        3.  [Design Questions](#orgcbf8918)
            1.  [Precondition and Heuristic Complexity](#orgf6c2e20)



<a id="orgffdd9c8"></a>

# Under-constrained Symbolic Execution IR&D

The purpose of this IR&D project is to extend [Crucible](crucible.md) with the capability to
perform under-constrained symbolic execution. Namely, to generate inputs for,
and symbolically execute, arbitrary functions inside a program without starting
from the program entrypoint, and without requiring significant specification
effort from a user.

This page consists of [Langston Barrett](https://github.com/langston-barrett)'s notes on this project.


<a id="org49b8945"></a>

## Prior Work: "Under-Constrained Symbolic Execution: Correctness Checking for Real Code"

An extension of [KLEE](klee.md) (called UC-KLEE) that analyzes [LLVM](llvm.md) bitcode.


<a id="org762389b"></a>

### Abstract

> Software bugs are a well-known source of security vulnerabilities. One technique
> for finding bugs, symbolic execution, considers all possible inputs to a program
> but suffers from scalability limitations. This paper uses a variant,
> under-constrained symbolic execution, that improves scalability by directly
> checking individual functions, rather than whole programs. We present UC-KLEE, a
> novel, scalable framework for checking C/C++ systems code, along with two use
> cases. First, we use UC-KLEE to check whether patches introduce crashes. We
> check over 800 patches from BIND and OpenSSL and find 12 bugs, including two
> OpenSSL denial-of-service vulnerabilities. We also verify (with caveats) that
> 115 patches do not introduce crashes. Second, we use UC-KLEE as a generalized
> checking framework and implement checkers to find memory leaks, uninitialized
> data, and unsafe user input. We evaluate the checkers on over 20,000 functions
> from BIND, OpenSSL, and the Linux kernel, find 67 bugs, and verify that hundreds
> of functions are leak free and that thousands of functions do not access
> uninitialized data.


<a id="orge20f44c"></a>

### Limitations of Traditional Symbolic Execution

Symbolc execution suffers from *path explosion*, and so is often unable to reach
code deep in the control-flow graph.


<a id="orged06cc7"></a>

### One Function at a Time

The **key difference** with classical symbolic execution seems to be that
underconstrained symbolic execution operations on **one function at a time**, rather
than whole programs.


<a id="orgb9fb04f"></a>

### No Specification Required

> without requiring a manual specification or even a single testcase


<a id="org7dff28e"></a>

### UC-KLEE Works On LLVM Bitcode

UC-[KLEE](klee.md) works on [LLVM](llvm.md) bitcode.


<a id="orgd94402f"></a>

### Why "Underconstrained"? False Positives!

Individual functions have *preconditions* that the symbolic execution tool can't
know, which means the inputs that it generates are *under-constrained*. This means
there may be false positives, where  the tool generates an input that doesn't
conform to the function's preconditions.


<a id="org44ec955"></a>

### Silencing False Positives

Users may manually annotate code (annotations are written in [C](c.md)).


<a id="org9a57fbc"></a>

### Input Generation with Lazy Initialization

All pointers begin in an *unbound* state. When an unbound pointer is compared to
null, UC-KLEE will fork. When an unbound pointer is loaded from or stored to,
UC-KLEE lazily allocates a block of memory.


<a id="org4abd412"></a>

#### K-bounding

To prevent infinite execution, UC-KLEE takes a command-line flag with a static
depth bound on all generated datastructures.


<a id="org74ef46c"></a>

#### No Aliasing Nor Cycles

UC-KLEE will never construct inputs with aliasing or cyclical datastructures.


<a id="org7267cf8"></a>

### Patch Checking

UC-KLEE can check that patches don't introduce bugs. It works via *crash
equivalence*, i.e. it will only report errors that introduce *new* crashes relative
to the old code.


<a id="org3b358d3"></a>

#### Path Pruning

UC-KLEE uses a static analysis to find paths in the new code that cannot execute
differing sequences of instructions from the old code, and soundly prunes them
from consideration for performance.


<a id="org5b509bb"></a>

#### Error Uniquing

UC-KLEE uniques errors by PC and error type.


<a id="org1b0d59b"></a>

#### Overriding Macros for Determinism

In the build system, UC-KLEE overrides the following C macros:

-   `__LINE__`
-   `VERSION`
-   `SRCID`
-   `DATE`
-   `OPENSSL_VERSION_NUMBER`


<a id="org33e08fd"></a>

#### Must-Fail Bugs

If there is a control-flow path such that it's infeasible to avoid an error
after you've followed that path, that's a *must-fail* bug.

TODO I need a deeper understanding of this.


<a id="orgeb39a3b"></a>

#### Verification

With some caveats, UC-KLEE can verify that a patch doesn't introduce any new
bugs ([up to the specified depth](#org4abd412)) by exhaustively checking every path.


<a id="orgbec5ef8"></a>

#### False Positives

The authors claim that there are three main classes of missing preconditions:

1.  Data structure invariants
2.  State machine invariants (???)
3.  API invariants

They provide an example of a buffer and it's length bundled in a `struct` where
UC-KLEE has no awareness that the integer represents the length of the buffer.

1.  Annotations

    These false positives may be partially alleviated with annotations written in [C](c.md).

    For one of the programs, the authors wrote **400 lines of annotations**. Seems like
    a lot, especially considering the number/rate of false positives.

    TODO catalog these

2.  Heuristics

    -   *Must-fail*: See above
    -   *Belief-fail*: A bug is more likely to be "true" if it involves a function
        "contradicting itself", i.e. dereferencing a pointer where a locally-added
        path constraint says the pointer is null. A form of [Belief Analysis](belief-analysis.md).
    -   *Concrete-fail*: assertion failure or memory error occurred with a concrete
        condition or pointer, respectively.

    > only 8.6% of the belief-fail errors for BIND and 20% of those for OpenSSL were
    > true bugs.

    So belief-fail doesn't sound *super* effective&#x2026;


<a id="orga11b4ff"></a>

### Generalized Checking

UC-KLEE provides a C++ interface for generic checkers.


<a id="org8069719"></a>

#### Missing Functions, Inline Assembly, and Symbolic Function Pointers

When UC-KLEE encounters a call to a function that doesn't have a definition in
the bitcode module, it skips it. This under-approximates the postcondition of
the function (which may write to memory), so may miss bugs. LB: I think it also
may cause false positives? Because you might have a concrete error later that
would have been prevented if that function had written to its arguments?

The authors report that over-approximation (havocing every global and piece of
memory reachable in the points-to graph from the function's arguments) caused
significant performance problems.

UC-KLEE also just skips inline assembly and symbolic function pointers.


<a id="org09c27a6"></a>

#### Uninitialized Data Checker

The authors say

> in practice, loads of uninitialized data are often intentional; they frequently
> arise within calls to `memcpy` or when code manipulates bit fields within a C
> `struct`.


<a id="org8872ad7"></a>

#### User Input Checker

While data generated by UC-KLEE must be considered under-constrained, data
received from the network, or read from files or environment variables can be
considered *fully-constrained*, because it really could be anything.

UC-KLEE tracks fully-constrained data via shadow memory, reporting its use in
bugs.

UC-KLEE conservatively assumes that the appearance of comparisons between
fully-constrained and under-constrained data in path conditions represents
sanitization of the fully-constrained data.


<a id="orgbe9bd02"></a>

#### Evaluation

The leak checker had a false positive rate of **90%**. Seems not much better than a
compiler warning or linter at that point&#x2026;

The authors claim that the combination of bugs found with the ability to *verify*
significant numbers of functions represents a significant step forward.


<a id="org320923e"></a>

#### Interesting Point About Byte Order

> Chou observed that data swapped from network byte order to host byte order is
> generally untrusted.


<a id="org1e6b325"></a>

### Implementation


<a id="org2ea9fd4"></a>

#### Object Sizes

When generating input data,

> If the size is too small, later accesses to this object may trigger
> out-of-bounds memory errors. On the other hand, a size that is too large can
> hide legitimate errors.

1.  Strategy 1: Backtracking

    One strategy was to pick an initial size based on type information where
    available, and backtrack whenever an out-of-bounds access happened.

2.  Strategy 2: Symbolic Sizes

    Another strategy is to use symbolic sizes for each object.


<a id="orge984819"></a>

#### Error Reporting

Unlike traditional symbolic execution, underconstrained symex can't report
whole-program inputs (basically, bytes), but instead generates pointer-rich
datastructures. The authors have a clever way to report errors.


<a id="orgc8fbc79"></a>

#### KLEE Optimizations

The authors use what [Crucible](crucible.md) calls "overrides", i.e. specialized models, for
functions like `strlen`.


<a id="org4017fdb"></a>

#### Lazy Constraints

Instead of eagerly querying SMT solvers at branches to see if one of them is
infeasible, UC-KLEE sometimes replaces the branch condition with a fresh
symbolic variable and a *lazy constraint* that it is equal to the branch
condition. In the case that no errors are reported on one of the branches, no
query is necessary. If an error is reported, the lazy constraint is added before
a query is omitted.


<a id="orgc72f5a9"></a>

#### Function Pointers

Emulation of [object-oriented](object-oriented-programming.md) code using structs and function pointers proved
problematic. There were some manual annotations that alleviated some of this.


<a id="org2bcfd55"></a>

## Design Notes


<a id="orgb5c6098"></a>

### High-Level Requirements

A minimal initial prototype would consist of a command-line program that takes
as input:

-   an LLVM bitcode module,
-   the (mangled) name of a function to execute, and
-   an input depth and/or size bound,

and produces as output either an "all clear" message, or some representation of
inputs to that function that trigger some kind of undesirable behavior.

An great final product would also include (in roughly decreasing priority order):

-   The ability to generate source-language-level programs that trigger the bug
-   Advanced heuristics for detecting false positives
-   Cross-language (C, C++, Java, Rust) support
-   Performance optimizations?


<a id="org0f3741d"></a>

### Initial Design

Rather than pursue lazy initialization (a la UC-KLEE), the prototype will
instead use an iterative, type- and error-driven approach. Instead of allocating
memory dynamically as it's used by the program, it will instead generate program
inputs from the program's type signature.

Specifically, the first input will be the smallest possible input of the correct type.
The tool will then execute the function on this input, and iteratively expand it:

-   If the symbolic execution succeeded with no safety condition violations,
    it will increase the input depth (up to the user-specified bound) and execute
    it again.

-   If some safety conditions were (potentially) violated, the tool will examine
    the error, and either:
    -   report it to the user (and optionally continue executing to find other problems), or
    -   use heuristics to decide that the error was likely a false positive (i.e., due to a
        unsatisfied precondition, such as an uninitialized global variable). The
        tool may then use further heuristics to generate further inputs or a program
        state/memory layout that satisfies the precondition. These may include:
        -   Allocating memory to back previously unmapped pointers
        -   Expanding the sizes of allocations
        -   Initializing global variables


<a id="orgcbf8918"></a>

### Design Questions


<a id="orgf6c2e20"></a>

#### Precondition and Heuristic Complexity

How complex of preconditions would we like to be able to deduce? Generally, as
we invest in deducing preconditions we may end up with fewer false positives, at
the cost of higher complexity.

Generally, any of the "relational" preconditions below would be considerably
more difficult to deduce in the general case, and somewhat more difficult to
generate arguments for.

Note that pointers in `crucible-llvm` are represented by a (natural, bitvector)
pair where the natural is the allocation ID, and the bitvector is its size.

1.  Nullness

    This is possibly the simplest precondition, stating that a pointer should be
    non-null. For example, we should deduce that the following function has a
    precondition that `x` is not null.

        int deref(int *x) {
          return *x;
        }

    This precondition also expresses **depth** constraints. If you have a linked list

        typedef struct node {
            int val;
            struct node *next;
        } node_t;

    You could express that it has length greater than three by saying that
    `l->next, =l->next->next`, and `l->next->next->next` are all non-null.

    You could deduce that a function (probably) has this sort of precondition if

    -   execution failed with a null pointer dereference, and
    -   the generated arguments contained a null pointer.

2.  Minimal Allocation Size

    If a function indexes a constant amount into an array, it likely has a
    precondition that said array has at least that much space.

    1.  Constant Minimal Allocation Size

        In this example, we could likely deduce that the allocation pointed to by `x`
        needs to have a size larger than `2` .

            int get_const(int *x) {
              return x[2];
            }

        You could deduce that a function (probably) has this sort of precondition if

        -   execution failed with an out-of-bounds read or write,
        -   the offset of the read or write is constant, and
        -   the allocation being pointed to was allocated during argument generation.

    2.  Relational Minimal Allocation Size

        In some similar cases, we may be able to deduce that the allocation pointed to
        by `x` needs to have a size larger than `i`:

            int get(int *x, size_t i) {
              return x[i];
            }

        If the index is involved in some kind of calculation, it would be more
        difficult, if not impossible. This may limit the utility of this kind of
        heuristic.

            int get(int *x, size_t i) {
              return x[i*2];
            }

        You could deduce that a function (probably) has this sort of precondition if

        -   execution failed with an out-of-bounds read or write,
        -   the allocation being pointed to was allocated during argument generation, and
        -   the offset of the read or write was a bitvector that appears inside one of the
            function's arguments.

3.  Bound by Allocation Size

    If a function indexes an array with an argument, it likely expects that the
    argument is within bounds of that array.

    1.  Bound by Constant Allocation Size

        In this case, we could probably deduce fairly easily that `i` needs to be less
        than `5`.

            int glob[5];
            int get(int i) {
              return glob[i];
            }

        You could deduce that a function (probably) has this sort of precondition if:

        -   execution failed with an out-of-bounds read or write,
        -   the offset of the read or write was a bitvector that appears inside one of the
            function's arguments,
        -   the size of the allocation was concrete, and
        -   the allocation was not allocated as part of argument generation.

    2.  Relational Bound by Allocation Size

        This is the converse case to [Relational Minimal Allocation Size](#orgfaab6bf).

4.  Required Write

    1.  To Arguments

        This function requires not *only* that it's argument has the right size (as in [Constant Minimal Allocation Size](#orgff7c439)), but *also* that there was a previous write to `x[2]`.

            int get_const(int *x) {
              return x[2];
            }

        For contrast, the following function does *not* require such a write:

            void write_const(int *x) {
              x[2] = 0;
            }

        You could deduce that a function (probably) has this sort of precondition if:

        -   execution failed with an uninitialized read, and
        -   the allocation being pointed to was allocated during argument generation.

    2.  To Globals

        This case is analogous to the above, but for global variables. In this case, the
        required write may just be initialization (Crucible doesn't always automatically
        allocate and initialize all global variables).
