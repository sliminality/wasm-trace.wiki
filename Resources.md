## Project

- [Nick's gist](https://gist.github.com/fitzgen/34073d61f2c358f2b35038fa263b74a3): original project description
- [WebAssembly Debugging Capabilities](https://fitzgen.github.io/wasm-debugging-capabilities/): enumerates functional requirements and nice-to-haves for WASM debugging.

Thinking roughly about this section of the [original gist](https://gist.github.com/fitzgen/34073d61f2c358f2b35038fa263b74a3):

> As a nested log where a call introduces new indenting and a return removes indenting. For example, show me the last N function calls that happened before this bug.
>
> ```
> call crate::mod::func(123, 456)
>   call crate::mod::helper(0)
>   return 42 from crate::mod::helper
>   call crate::mod::another()
>     call util::blah(986, 345)
>     return from util::blah
>   return 1 from crate::mod::another
> ```

It seems like some of the following might be useful:

- [Building Rust with debug symbols](https://rust-lang-nursery.github.io/rust-wasm/game-of-life/debugging.html#building-with-debug-symbols) to get the `crate::mod::func` and `crate::mod::another`, etc. annotations
- [Binaryen's `LogExecution` pass](https://github.com/WebAssembly/binaryen/blob/master/src/passes/LogExecution.cpp), which appears to have a lot in common with LLVM passes (`visitFunction`, the IR format, etc.)
    - Although after skimming this quickly, I'm not sure I'm completely clear on the approach used, particularly the `builder.makeCallImport` parts.
- If we decide to go with [`parity-wasm`](https://github.com/paritytech/parity-wasm/): [example injection pass](https://github.com/paritytech/parity-wasm/blob/master/examples/inject.rs)

## WebAssembly semantics

- [WebAssembly Stack Model](https://docs.google.com/document/d/1CieRxPy3Fp62LQdtWfhymikb_veZI7S9MnuCZw7biII/edit) and this [discussion](https://github.com/WebAssembly/binaryen/issues/663)
- [WebAssembly Reference](https://github.com/sunfishcode/wasm-reference-manual/blob/master/WebAssembly.md#l-call-instruction-family) for instructions

- [Bringing the Web up to Speed with WebAssembly](http://delivery.acm.org/10.1145/3070000/3062363/pldi17-main166.pdf) (PLDI '17)

## Tools

- [WasmFiddle](https://wasdk.github.io/WasmFiddle/) and [WasmExplorer](https://mbebenita.github.io/WasmExplorer/) for fast experimentation with C++
  - [Example: Simple function calls](https://wasdk.github.io/WasmFiddle/?6dcem)

- [Advanced Tools for WebAssembly](https://webassembly.org/getting-started/advanced-tools/)

  Of particular note:
  > Using wasm2wast and wast2wasm together allows lossless round tripping of WebAssembly binaries, and provides developers with a convenient way to manipulate the content of WebAssembly binaries using external tools.