cmake_minimum_required(VERSION 3.22)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)

project(Charger C ASM)

set(PRJ_ROOT ${CMAKE_CURRENT_SOURCE_DIR})
set(LINKER_SCRIPT ${PRJ_ROOT}/STM32L476RGTX_FLASH.ld)

function(parse_semver PREFIX VERSION)
    if(NOT VERSION MATCHES "^([0-9]+)\\.([0-9]+)\\.([0-9]+)$")
        message(FATAL_ERROR "${PREFIX} value '${VERSION}' must be MAJOR.MINOR.PATCH (e.g. 1.0.0)")
    endif()
    set(${PREFIX}_MAJOR ${CMAKE_MATCH_1} PARENT_SCOPE)
    set(${PREFIX}_MINOR ${CMAKE_MATCH_2} PARENT_SCOPE)
    set(${PREFIX}_PATCH ${CMAKE_MATCH_3} PARENT_SCOPE)
endfunction()

if(NOT FW_VERSION)
    message(FATAL_ERROR "FW_VERSION is required (firmware version), e.g. -DFW_VERSION=1.0.0")
endif()

parse_semver(FW_VERSION "${FW_VERSION}")

set(GENERATED_DIR ${CMAKE_BINARY_DIR}/generated)
configure_file(
    ${PRJ_ROOT}/Core/Configuration/version.h.in
    ${GENERATED_DIR}/version.h
    @ONLY)

set(CPU_PARAMETERS
    -mcpu=cortex-m4
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
    -mthumb)

add_compile_options(
    ${CPU_PARAMETERS}
    -ffunction-sections
    -fdata-sections
    -fcommon
    -Wall
    -Wno-error=implicit-function-declaration
    -Wno-error=incompatible-pointer-types
    -Wno-error=return-mismatch
    $<$<CONFIG:Debug>:-O0>
    $<$<CONFIG:Debug>:-g3>
    $<$<CONFIG:Release>:-Os>
    $<$<CONFIG:Release>:-g0>)

add_compile_definitions(
    STM32L476xx
    USE_HAL_DRIVER
    $<$<CONFIG:Debug>:DEBUG>)

set(INCLUDE_DIRS
    ${GENERATED_DIR}
    ${PRJ_ROOT}/Core/Inc
    ${PRJ_ROOT}/Core/Application
    ${PRJ_ROOT}/Core/Configuration
    ${PRJ_ROOT}/Core/Drivers/Platform/AnalogIN
    ${PRJ_ROOT}/Core/Drivers/Platform/GPIO
    ${PRJ_ROOT}/Core/Drivers/Platform/I2C
    ${PRJ_ROOT}/Core/Drivers/Platform/System
    ${PRJ_ROOT}/Core/Drivers/Platform/Timer
    ${PRJ_ROOT}/Core/Drivers/Platform/UART
    ${PRJ_ROOT}/Core/Drivers/Platform/USB_CDC
    ${PRJ_ROOT}/Core/HAL/BQ25180
    ${PRJ_ROOT}/Core/HAL/M24C32
    ${PRJ_ROOT}/Core/Middlewares/Services/Charger
    ${PRJ_ROOT}/Core/Middlewares/Services/Configuration
    ${PRJ_ROOT}/Core/Middlewares/Services/Control
    ${PRJ_ROOT}/Core/Middlewares/Services/Logging
    ${PRJ_ROOT}/Core/Middlewares/Services/System
    ${PRJ_ROOT}/Core/Middlewares/ThirdParty/USB_DEVICE/App
    ${PRJ_ROOT}/Core/Middlewares/ThirdParty/USB_DEVICE/Target
    ${PRJ_ROOT}/Core/Middlewares/ThirdParty/STM32_USB_Device_Library/Core/Inc
    ${PRJ_ROOT}/Core/Middlewares/ThirdParty/STM32_USB_Device_Library/Class/CDC/Inc
    ${PRJ_ROOT}/Drivers/STM32L4xx_HAL_Driver/Inc
    ${PRJ_ROOT}/Drivers/STM32L4xx_HAL_Driver/Inc/Legacy
    ${PRJ_ROOT}/Drivers/CMSIS/Device/ST/STM32L4xx/Include
    ${PRJ_ROOT}/Drivers/CMSIS/Include
    ${PRJ_ROOT}/Middlewares/Third_Party/FreeRTOS/Source/include
    ${PRJ_ROOT}/Middlewares/Third_Party/FreeRTOS/Source/CMSIS_RTOS_V2
    ${PRJ_ROOT}/Middlewares/Third_Party/FreeRTOS/Source/portable/GCC/ARM_CM4F)

file(GLOB_RECURSE APP_SOURCES CONFIGURE_DEPENDS
    ${PRJ_ROOT}/Core/*.c
    ${PRJ_ROOT}/Drivers/*.c
    ${PRJ_ROOT}/Middlewares/*.c)

set(STARTUP_SOURCE ${PRJ_ROOT}/Core/Startup/startup_stm32l476rgtx.s)

add_executable(${CMAKE_PROJECT_NAME} ${APP_SOURCES} ${STARTUP_SOURCE})

target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE ${INCLUDE_DIRS})

target_link_options(${CMAKE_PROJECT_NAME} PRIVATE
    ${CPU_PARAMETERS}
    -T${LINKER_SCRIPT}
    --specs=nano.specs
    --specs=nosys.specs
    -u_printf_float
    -u_scanf_float
    -Wl,--gc-sections
    -Wl,--start-group -lc -lm -Wl,--end-group
    -Wl,--print-memory-usage
    -Wl,-Map=${CMAKE_PROJECT_NAME}.map)

set_target_properties(${CMAKE_PROJECT_NAME} PROPERTIES
    LINK_DEPENDS ${LINKER_SCRIPT})

add_custom_command(TARGET ${CMAKE_PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${CMAKE_PROJECT_NAME}>)

add_custom_command(TARGET ${CMAKE_PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex   $<TARGET_FILE:${CMAKE_PROJECT_NAME}> ${CMAKE_PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${CMAKE_PROJECT_NAME}> ${CMAKE_PROJECT_NAME}.bin)
