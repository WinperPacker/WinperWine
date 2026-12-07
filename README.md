# WinperWine

**A custom Wine Staging fork, optimized for macOS and Apple Silicon.**

WinperWine is the engine powering Winper. It is designed to bridge the gap between Windows applications and macOS, providing native hardware acceleration through Apple's D3DMetal and Metal frameworks.

## Why WinperWine?
Standard Wine distributions often require manual configuration (Winetricks) and lack out-of-the-box support for specific frameworks. WinperWine solves this by embedding critical libraries and applying custom patches directly into the build.

### Key Features
- **Pre-bundled libraries:** Visual C++ Redistributables, .NET Framework, and fonts are pre-configured.
- **D3DMetal Integration:** Native DX12 to Metal translation out of the box.
- **Steam CEF Fix:** Custom patches to bypass the infamous black screen issue in the Steam login window.
- **Optimized for Apple Silicon:** Compiled specifically for arm64 architectures.

## Repository Structure
- `patches/`: Custom `.patch` files applied during the build.
- `scripts/`: Automation scripts for fetching and preparing the source.
- `.github/workflows/`: CI/CD pipelines for automated cloud compilation.

## How to Build
We use GitHub Actions for compilation. The build process automatically pulls the latest Wine Staging source, applies our patches, and compiles it for macOS. 

*Maintained by LurriollyTechniks.*
