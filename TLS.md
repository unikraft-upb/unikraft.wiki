# Thread-local storage in Unikraft

[Thread-local storage in detail](https://docs.google.com/document/d/1gaqiCcqVHBwhtLrNC7_bwfNRtSUk66WaFjkLCaPwZkg/edit#heading=h.a9l0gpe7tnc7)

[GCOV TLS-related issue](https://github.com/unikraft/unikraft/issues/74)

[Rust issue with GOT - not directly connected to TLS](https://github.com/unikraft/unikraft/issues/72)

TLS is in `uksched`. `newlib` requires a pointer to the TLS area.

A field specifically added for newlib in the `ukthread` structure (`rentr` or smth). It's a pointer to a newlib structure.

FS points to the TCB. And the TLS area should be just before that.

The compiler will put the instruction to access the TCB.

Two things:
* a structure that is newlib-specific
* compiler-instrumentation: the register + context (stack, instruction); the register is 

When the compiler emits some instructions they have to be aligned. The TLS section should be aligned on 32 bytes (for SSE).

The simplest way is to align it to 32 / 64 bytes.

Initialization of thread is copying the template.

For Musl it works. TCB points to a different structure in uksched. In Musl it's a different structure.

TLS is OK, TCB is not OK.

I've looked into pthread embedded, I need to still look there.

Maybe we can patch Musl to reuse the same mechanism in newlib.

OSv had a similar issue with TLS (from binary compatibility). They had a blog post somewhere. They forced it by compiling the library as a shared object (.so).

In a static image, the TLS sections are merged into a single block. But if we used a `.so` library, it will use the dynamic relocation model and the compiler will not access the TLS.

Costi: OSv now works.

Can we do a copy of the TLS in the boot stack and use that? Use a boot TLS + `uk_ctx` on the boot stack. We pre-initialize it. When scheduling is enabled it will copy the required information to the actual location of TLS. A compile time initialization of a boot TLS.

Look for ISRFLAGS in the source code.

Maybe you can create a similar creation mechanisms for Musl. Libraries should be portable irrespective of pthread being there or not.