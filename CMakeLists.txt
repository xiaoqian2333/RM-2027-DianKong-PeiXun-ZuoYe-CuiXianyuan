cmake_minimum_required(VERSION 3.22)

project(ServoPwmOledUart C ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_compile_options(
    -mcpu=cortex-m3 -mthumb -ffunction-sections -fdata-sections -fno-common
    $<$<COMPILE_LANGUAGE:ASM>:-x$<SEMICOLON>assembler-with-cpp>
)

set(HAL Drivers/STM32F1xx_HAL_Driver)
set(CMSIS Drivers/CMSIS)

add_executable(${PROJECT_NAME}.elf
    Core/Src/main.c
    Core/Src/stm32f1xx_it.c
    Core/Src/system_stm32f1xx.c
    Core/Src/startup_stm32f103xb.s
    Core/Src/servo_control.c
    Core/Src/software_i2c.c
    Core/Src/ssd1306_oled.c
    ${HAL}/Src/stm32f1xx_hal.c
    ${HAL}/Src/stm32f1xx_hal_cortex.c
    ${HAL}/Src/stm32f1xx_hal_dma.c
    ${HAL}/Src/stm32f1xx_hal_flash.c
    ${HAL}/Src/stm32f1xx_hal_flash_ex.c
    ${HAL}/Src/stm32f1xx_hal_gpio.c
    ${HAL}/Src/stm32f1xx_hal_rcc.c
    ${HAL}/Src/stm32f1xx_hal_rcc_ex.c
    ${HAL}/Src/stm32f1xx_hal_tim.c
    ${HAL}/Src/stm32f1xx_hal_tim_ex.c
    ${HAL}/Src/stm32f1xx_hal_uart.c
)

target_compile_definitions(${PROJECT_NAME}.elf PRIVATE USE_HAL_DRIVER STM32F103xB)
target_include_directories(${PROJECT_NAME}.elf PRIVATE
    Core/Inc
    ${HAL}/Inc/Legacy
    ${HAL}/Inc
    ${CMSIS}/Device/ST/STM32F1xx/Include
    ${CMSIS}/Include
)
target_compile_options(${PROJECT_NAME}.elf PRIVATE -Wall -Wextra -Wno-unused-parameter)

target_link_options(${PROJECT_NAME}.elf PRIVATE
    -mcpu=cortex-m3 -mthumb
    --specs=nano.specs --specs=nosys.specs
    -T${CMAKE_SOURCE_DIR}/STM32F103C8Tx_FLASH.ld
    -Wl,--gc-sections,-Map=${CMAKE_BINARY_DIR}/${PROJECT_NAME}.map
)
target_link_libraries(${PROJECT_NAME}.elf PRIVATE c m)

add_custom_command(TARGET ${PROJECT_NAME}.elf POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -Oihex $<TARGET_FILE:${PROJECT_NAME}.elf> ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -Obinary $<TARGET_FILE:${PROJECT_NAME}.elf> ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.bin
    COMMENT "Creating HEX and BIN firmware images"
)
