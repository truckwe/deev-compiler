# Deev Compiler

Free browser-based coding workspace hosted on GitHub Pages.

## Current version

- Monaco code editor
- JavaScript execution in a short-lived Web Worker
- Python execution through Pyodide (loaded from its public CDN on first run)
- C and C++ editor templates
- Responsive dark interface

## Important: Windows EXE export

This version does not yet produce native Windows EXE files. GitHub Pages is static hosting and cannot run server-side compilers. A true EXE builder needs a Windows-targeting compiler toolchain running in a safe, isolated build environment. The site clearly labels this limitation; it does not pretend that browser execution creates an EXE.

## Enable GitHub Pages

1. Open Settings in this repository.
2. Select Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select branch main and folder /(root), then Save.
5. Wait for deployment. GitHub will show the published URL in the Pages settings.

## Safety

Do not expose an unauthenticated service that compiles and runs arbitrary user code. Any future build service must use isolated jobs, strict time and memory limits, and must not expose host files or secrets.
