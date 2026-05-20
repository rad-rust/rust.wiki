## DLR WebAssembly Interpreter Unsafe Rust Overview

### Summary

In almost all cases, unsafe Rust is used to either enforce careful checking of invariants or to perform more efficient operations once invariants are validated. So, almost all unsafe code can be replaced with a safe alternative, requiring only minor runtime or memory overhead. With some small tweaks, I was able to remove almost all unsafe code from this project.

Each unsafe block also has a safety comment explaining its usage or the invariant being relied upon, making tracking unsafe code across this repo much easier.

---

### Using Unsafe Code to Enforce Invariants

For example, look at the definition of `IdxVec::get` in `src/core/indices.rs`:

```rust
impl<I: Idx, T> IdxVec<I, T> {
    pub unsafe fn get(&self, index: I) -> &T {
        let index = index.into_inner().into_usize();
        self.inner
            .get(index)
            .expect("this to be a valid index due to the safety guarantees made by the caller")
    }
}
```

`IdxVec` is an indexable vector for WASM definitions. Its `IdxVec::get` method is marked unsafe because it assumes the caller has already validated the index.

The code currently uses the safe `get` and `expect` methods instead of the unsafe `get_unchecked` (a comment exists to change it to `get_unchecked` once all calls are validated), but `IdxVec::get` remains unsafe because the index validity guarantee is the caller's responsibility.

In `src/validation/code.rs` the parser first validates indices and then uses the unsafe calls:
```rust
let type_idx = *unsafe { c_funcs.get(func_idx) };
let func_ty = unsafe { fn_types.get(type_idx) };
...
let tab = unsafe { c_tables.get(table_idx) };
```

Those calls are accompanied by safety comments that explain the guarantee established by prior validation. This way, the user is reminded to carefully check the invariants before calling the method, even though there is no unsafe code within `IdxVec::get`.

---

### Using Unsafe Code For Efficiency When Safety Is Checked at Runtime
Consider this example from `src/execution/store/linear_memory.rs`:

```rust
let dst = unsafe { lock_guard.get_unchecked(i + index) };
dst.store(byte, Ordering::Relaxed);
```

Since it's already known that `i+index` is a valid index into `lock_guard` (and thus our invariant is validated), the code uses the unsafe `get_unchecked` method to avoid repeated bounds checking.

This can be replaced with the safe alternative
```rust
let dst = lock_guard.get(i + index).expect("lock guard index should be valid");
```

---

Another example of this appears in `src/execution/value_stack.rs`:

Rust's `core::mem::MaybeUninit` is used to avoid initializing fields that are invalid for the base call frame.

```rust
pub(crate) struct CallFrame {
    pub return_func_addr: MaybeUninit<FuncAddr>,
    pub return_addr: MaybeUninit<usize>,
    pub return_stp: MaybeUninit<usize>,
}
```

Instead, this can be rewritten safely with `Option<T>`:
```rust
pub(crate) struct CallFrame {
    pub return_func_addr: Option<FuncAddr>,
    pub return_addr: Option<usize>,
    pub return_stp: Option<usize>,
}
```

The invariant that only non-base frames contain initialized return metadata is validated before calling the unsafe `assume_init` method:
```rust
if self.call_frame_count() == 0 {
    None
} else {
    unsafe {
        Some((
            return_func_addr.assume_init(),
            return_addr.assume_init(),
            return_stp.assume_init(),
        ))
    }
}
```


Though the unsafe code is always okay because the invariant is checked, we can replace the unsafe `assume_init` method safely with:
```rust
if self.call_frame_count() == 0 {
    None
} else {
    Some((
        return_func_addr.expect("return function address should be valid"),
        return_addr.expect("return address should be valid"),
        return_stp.expect("return stack pointer should be valid"),
    ))
}
```

A small amount of additional memory and branching overhead is required in exchange for eliminating MaybeUninit-based invariants from the stack frame logic, and we still don't have to initialize those fields for the base frame (though another option would be to store them as `T` instead of `Option<T>` and give a default value for the base stack)


---

### Spinlock
Throughout the entire codebase, the only unsafe code that cannot be eliminated is the spinlock in `src/core/rw_spinlock.rs`:

```rust
impl<T> Deref for WriteLockGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.lock.inner.get() }
    }
}
```

Here, since the spinlock needs to have writers across multiple threads, it explicitly must violate Rust's guarantee of compile-time exclusive mutability across threads and dynamically enforce it instead. So, this cannot be replaced with a safe alternative.

---

### Conclusion:

The `DLR Wasm Interpreter` project uses unsafe Rust in a controlled way. Unsafe blocks are either:

- a safe contract boundary around an invariant (often index validity), or
- an unsafe faster operation after an invariant has already been checked (although improper validation of the invariant can cause UB or crashes).

Both of which can be easily replaced with safe alternatives for little to no overhead.

The only exception to this rule is code within `src/core/rw_spinlock.rs`, which controls the lock primitive.
