Compile
```shell
cargo build --example breakout --target wasm32-wasip2 --release
```

Copy out wasm
```shell
cp ./target/wasm32-wasip2/release/examples/breakout.wasm ./breakout.wasm
```