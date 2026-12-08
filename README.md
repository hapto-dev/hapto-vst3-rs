# hapto-vst3-rs

Rust bindings for the VST 3 API, generated from Steinberg's C++ headers. The
crate has smart pointers for calling COM objects and traits for implementing
COM interfaces in Rust. The bindings themselves are unsafe, and the crate
doesn't wrap the VST 3 API in a safe one.

[Hapto](https://github.com/hapto-dev/hapto) maintains this crate for its VST3
exporter, so that Hapto doesn't wait on another project for a new VST 3 SDK.
It began as a copy of Micah Johnston's
[vst3-rs](https://github.com/coupler-rs/vst3-rs) at commit `b2a45f2`, after
the `vst3` crate's 0.3.0 release, and keeps that history. Its API is the same
as `vst3` 0.3.0's.

The bindings come from VST 3 SDK 3.8.0. Its headers are in
`vst3sdk/pluginterfaces`, a submodule of Steinberg's
[vst3_pluginterfaces](https://github.com/steinbergmedia/vst3_pluginterfaces).

## Usage

The crate isn't on crates.io yet, so depend on this repository. If you name
the dependency `vst3`, code written for the `vst3` crate keeps its paths, such
as `vst3::Steinberg::Vst::IComponent`.

```toml
[dependencies]
vst3 = { package = "hapto-vst3", git = "https://github.com/hapto-dev/hapto-vst3-rs" }
```

## Updating the bindings

The generated bindings are committed in `src/bindings.rs`, so building the
crate needs neither the SDK nor libclang. The generator in `generate` reads the
headers through `com-scrape`, which needs libclang.

```sh
git submodule update --init
cargo run --release -p generate
```

CI runs the generator on Windows, macOS and Linux, and it fails if the result
differs from the committed file. The generator writes LF line endings, so on
Windows set `core.autocrlf` to `false` in your clone before you check files
out.

The generator loads the newest libclang it finds, or the one in the directory
that `LIBCLANG_PATH` names. On Windows, Visual Studio's C++ library rejects a
Clang older than the one Visual Studio ships, so point `LIBCLANG_PATH` at
Visual Studio's own, in `VC\Tools\Llvm\x64\bin` under its installation
directory.

To move to a new SDK, check out its tag in `vst3sdk/pluginterfaces`, run the
generator, and commit the submodule and `src/bindings.rs` together.

## License

The crate is distributed under the terms of both the
[MIT license](LICENSE-MIT) and the
[Apache license, version 2.0](LICENSE-APACHE), as `vst3` was. Contributions
are accepted under the same terms. Steinberg's headers have their own MIT
license, in `vst3sdk/pluginterfaces/LICENSE.txt`.
