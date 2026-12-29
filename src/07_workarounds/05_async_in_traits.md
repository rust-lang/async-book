# `async` in Traits

Since [Rust 1.75](https://blog.rust-lang.org/2023/12/28/Rust-1.75.0/),
you can write `async fn` in a trait on stable Rust. For example, a caller
can use a generic parameter to select the implementation:

```rust,edition2021
trait Fetch {
    async fn fetch(&self) -> u32;
}

struct Cache;

impl Fetch for Cache {
    async fn fetch(&self) -> u32 {
        42
    }
}

async fn load(source: &impl Fetch) -> u32 {
    source.fetch().await
}
```

Each implementation can return a different concrete future type. The
compiler knows which one to use in `load`, so the method needs no allocation
just to return its future.

What if you want to choose the implementation at runtime? Changing
`&impl Fetch` to `&dyn Fetch` above won't compile because the `async`
method makes this trait incompatible with dynamic dispatch. The
[`async-trait` crate](https://docs.rs/async-trait/) can provide a common
return type by boxing the future, at the cost of an allocation per call.

For public traits, also consider whether callers need the returned future
to implement `Send`. See the [Async Working Group's guidance](https://blog.rust-lang.org/2023/12/21/async-fn-rpit-in-traits/).
