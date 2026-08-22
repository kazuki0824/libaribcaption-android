# Building with Android Soong

This repository includes an `Android.bp` for building libaribcaption directly inside an AOSP source tree.
The Soong module mirrors the default Android CMake configuration: a static library, the Android font provider,
the FreeType renderer, and the bundled tinyxml2 parser.

## Source-tree placement

Place this repository anywhere below the AOSP source root where Soong scans `Android.bp` files, for example:

```text
external/libaribcaption/
```

Then build the library after selecting an Android target:

```sh
source build/envsetup.sh
lunch <product>-userdebug
m libaribcaption
```

## Depending on libaribcaption

A native Soong module can link it as a static library:

```bp
cc_library_shared {
    name: "example_caption_consumer",
    srcs: ["example.cpp"],
    static_libs: ["libaribcaption"],
}
```

The public `include/aribcaption` headers and the Soong-specific generated-config equivalent are exported by
`libaribcaption`, so consumers do not need to add repository-local include paths manually.

## FreeType dependency and partition variants

The Android CMake configuration requires FreeType. The Soong module therefore links AOSP's dependency-free
static FreeType module, `libft2.nodep`.

The module intentionally does not advertise extra partition availability such as `vendor_available`. Consumers
should use the core variant unless the target tree has explicitly validated additional image variants and their
transitive FreeType dependencies.

AOSP's `libft2.nodep` does not universally provide a product variant. If product-interface enforcement is enabled,
a `product_specific: true` consumer cannot depend on this full renderer module unless the target tree provides a
product-available FreeType dependency. In that case, either place the native consumer in a compatible partition
(such as `system`/`system_ext`) or provide an appropriate product-available FreeType integration in the product tree.

## Keeping Soong in sync with CMake

`Android.bp` mirrors the Android + FreeType source and compile configuration selected by `CMakeLists.txt`. When
adding or removing sources from that CMake path, update the Soong source list at the same time.

CMake generates `aribcc_config.h` from `include/aribcaption/aribcc_config.h.in`. Soong does not run that CMake
configuration step, so `soong/include/aribcc_config.h` contains the equivalent fixed Android configuration.
When changing the project version or the default Android renderer configuration, update this header together with
`CMakeLists.txt`.
