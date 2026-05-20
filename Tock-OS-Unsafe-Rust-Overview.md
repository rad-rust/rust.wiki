### Summary

Tock uses unsafe Rust extensively, since as an embedded operating system it must directly interact with memory mapped hardware registers, interrupt handlers, FFI boundaries, and more, making much of the unsafe code fundamentally required. However, this is restricted to the core kernel code, since capsules (drivers) forbid unsafe Rust.

---

One of the most common unsafe patterns in Tock is the use of `StaticRef`, which casts a raw address to a memory mapped register.

```rust
unsafe { StaticRef::new(0x4000_5400 as *const I2CRegisters) };
```

Rust cannot verify if the address is valid, so this category of unsafe code cannot realistically be eliminated.

---

### FFI and ABI Boundaries

Tock also uses many `unsafe extern "C"` functions for C FFI.

Example:

```rust
pub trait CortexMVariant {
    const GENERIC_ISR: unsafe extern "C" fn();
    const SYSTICK_HANDLER: unsafe extern "C" fn();
    const SVC_HANDLER: unsafe extern "C" fn();
    const HARD_FAULT_HANDLER: unsafe extern "C" fn();
}
```

These definitions are inherently unsafe and cannot realistically be made fully safe.

---

### Pointer Arithmetic and Process Memory Layout

Tock also uses a lot of unsafe code around process memory management.

Example from `kernel/src/process_standard.rs`:

```rust
unsafe {
    let (app_memory, kernel_memory) =
        raw_slice_split_at_mut(allocated_padded_memory, app_memory_start_offset);

    let (grant_ptrs_region, kernel_memory) =
        raw_slice_split_at_mut(kernel_memory, grant_ptrs_size);
}
```
This code is unsafe because the `raw_slice_split_at_mut` performs unchecked pointer arithmetic.

There could be some opportunity to rewrite this with safer slice APIs, but it would introduce additional runtime checks and additional overhead during process creation.

---

### Inline Assembly

Tock contains >100 instances of inline assembly, for instance

```rust
asm!(
    "
    mrs r0, ipsr
    ",
    out("r0") interrupt_number,
    options(nomem, nostack, preserves_flags),
);
```

This category is fundamentally unavoidable in an OS, and can have any effect on the program or memory.

---

### Conclusion

Unlike most typical Rust applications, Tock requires much lower level access to the machine. As a result, a substantial amount of unsafe Rust is required. In addition, there are many other instances of unsafe code in the project that weren't covered here (the keyword `unsafe` appears over 2000 times in Rust source files!).

Smaller unsafe patterns could be replaced with safe alternatives, like with some `NonNull`, `MaybeUninit`, and `transmute` usages, but overall Tock fundamentally requires unsafe Rust as part of its design.