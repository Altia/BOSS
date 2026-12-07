# Binary Open Source Software Packages

Welcome! This repository contains pre-built libraries and include files for popular open source packages that are (sometimes) difficult to build and/or too time consuming to build frequently in an automated build environment.  Feel free to use this (AS-IS, at your own risk, etc.), however do be aware of some caveats:

## V8
V8 has been compiled in such a way to be compatible with build configurations that are not well supported out-of-the-box, In particular:

* Compiled as a monolithic static library via Visual Studio 2019 (16.11)
* Compiled with the /MD[d] flag for projects that use dynamic linking
* Built with the following project arguments (args.gn):

````
is_clang = false
use_lld = false
v8_enable_system_instrumentation = false
is_component_build = false
is_debug = [true|false]
enable_iterator_debugging = [true|false]
v8_static_library = true
v8_monolithic = true
v8_enable_test_features = false
v8_use_external_startup_data = false
v8_enable_webassembly = false
v8_enable_i18n_support = false
use_custom_libcxx = false
target_cpu = "x64"
use_goma = false
dcheck_always_on = false
treat_warnings_as_errors = false
symbol_level = [1|0]
````

## glslang and MoltenVK for macOS
The macOS packages hold static libraries for programs that compile GLSL to SPIR-V and run Vulkan on Metal. Both packages are built in the same way:

* Static libraries (`.a`), Release
* Universal: each library holds both arm64 and x86_64
* The zip holds `include/`, `prebuilt/macos/Release/`, `LICENSE.txt` and a version file (`GLSL_VERSION` or `MVK_VERSION`)
* The package file gives the SHA-1 of the zip (`hash`, as for the other packages) and also its SHA-256 (`sha256`)

### glslang 15.0.0 (`glslang/15.0.0-macos.json`)
* Built from the upstream `15.0.0` tag, with the SPIRV-Tools and SPIRV-Headers commits that its `known_good.json` names:
  * SPIRV-Tools `6dcc7e350a0b9871a825414d42329e44b0eb8109`
  * SPIRV-Headers `2a9b6f951c7d6b04b6c21fe1bf3f475b68b84801`
* Minimum macOS version 13.0
* `include/SPIRV/` is beside `include/glslang/`, as in the Windows package
* `LICENSE.txt` is the glslang license file. SPIRV-Tools, which is in the libraries, is under the Apache License 2.0.
* Built with the following CMake options:

````
-G Ninja
-DCMAKE_BUILD_TYPE=Release
-DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
-DCMAKE_OSX_DEPLOYMENT_TARGET=13.0
-DBUILD_SHARED_LIBS=OFF
-DENABLE_OPT=ON
-DGLSLANG_TESTS=OFF
-DGLSLANG_ENABLE_INSTALL=ON
-DENABLE_GLSLANG_BINARIES=OFF
-DSPIRV_SKIP_TESTS=ON
-DSPIRV_SKIP_EXECUTABLES=ON
-DSPIRV_WERROR=OFF
````

### MoltenVK 1.4.2 (`moltenvk/1.4.2-macos.json`)
* The official KhronosGroup v1.4.2 release, not rebuilt: `MoltenVK-macos.tar` (SHA-256 `f95765a6229cb7b915990a2890ce12ebe36a730b021545d3d52ae69ce4c4024e`), repackaged
* `prebuilt/macos/Release/libMoltenVK.a` is the static library from `MoltenVK.xcframework`, and `include/MoltenVK/` holds its headers
* Minimum macOS version 12.0
* `LICENSE.txt` is the MoltenVK license (Apache License 2.0)
* A program that links `libMoltenVK.a` also links the C++ standard library and these system frameworks: Metal, Foundation, QuartzCore, IOSurface, IOKit, CoreGraphics and AppKit
