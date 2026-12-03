# Less tool noise, an Overseer mod that uses RTK (unofficial)

[RTK](https://github.com/rtk-ai/rtk) is a separate project by rtk-ai. This mod connects it to [Overseer](https://beelol.github.io/overseer-site/), a Mac app for running coding agents. The mod is not made, endorsed by or affiliated with that project.

This mod is a recipe: it shortens successful `cargo test` output before the model reads it, with [RTK](https://github.com/rtk-ai/rtk), and keeps the exact original recoverable. RTK's release file is downloaded from its GitHub release and checked against the SHA-256 in `mod.toml`; this repository holds only the recipe. A newer RTK release shows in Overseer's Mods list as an update to review. OpenCode only, on Apple silicon Macs.

To install it, open the Mods menu in Overseer, choose **Install from GitHub…** and enter `github.com/beelol/overseer-mod-less-tool-noise@v3`.

## License

Licensed under either of:

* MIT License ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)
* Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)

at your option. Copyright (c) 2026 STATION 42 INTERACTIVE LLC.

This repository holds no upstream files. Overseer downloads the [RTK](https://github.com/rtk-ai/rtk) release named in `mod.toml` and checks its SHA-256. RTK is under the Apache License 2.0 and stays under its own licence and holder.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions. Each commit carries a DCO `Signed-off-by:` line; see [CONTRIBUTING.md](CONTRIBUTING.md).
