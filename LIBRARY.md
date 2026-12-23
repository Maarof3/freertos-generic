# Using freertos-generic as a library

Based on FreeRTOS-Kernel V11.3.3 (MIT). Kernel sources are unmodified, so upstream merges stay clean.

## In your project

```bash
git submodule add https://github.com/Maarof3/freertos-generic.git external/freertos
```

```cmake
# Your FreeRTOSConfig.h lives in your project, not in the library.
add_library(freertos_config INTERFACE)
target_include_directories(freertos_config INTERFACE ${CMAKE_SOURCE_DIR}/config)

set(FREERTOS_PORT GCC_ARM_CM4F CACHE STRING "")  # match your MCU
set(FREERTOS_HEAP 4 CACHE STRING "")

add_subdirectory(external/freertos)
target_link_libraries(app freertos_kernel)
```

Start your FreeRTOSConfig.h from `examples/template_configuration/FreeRTOSConfig.h`.

## Updating

```bash
git fetch upstream --tags
git merge <new-release-tag>
```
