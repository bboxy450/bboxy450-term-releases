<img src="bboxy.png" width="120" align="right" alt="bboxy450">

# bboxy450-singularity releases

Signed builds of **bboxy450-singularity**, the GPU terminal for running agent swarms.

## Install

```sh
brew tap bboxy450/tap
brew trust --tap bboxy450/tap
brew install --cask bboxy450-term
xattr -dr com.apple.quarantine /Applications/bboxy450-term.app   # once: not yet notarized
```

Download a signed macOS ZIP from [Releases](https://github.com/bboxy450/bboxy450-singularity-releases/releases). Existing releases retain their original filenames and bundle paths.

## Verify

Every release ships a SHA-256 and a detached GPG signature from key `9B07E849480C68328CA20684844ECC0587DE7AB0` (Boxy, bboxy450).

```sh
gpg --verify bboxy450-term-<version>-macos-arm64.zip.asc bboxy450-term-<version>-macos-arm64.zip
shasum -a 256 -c bboxy450-term-<version>-macos-arm64.zip.sha256
```

The crates are on [crates.io](https://crates.io/users/bboxy450) under the same version.

## Platforms

macOS on Apple silicon first. Linux follows.
