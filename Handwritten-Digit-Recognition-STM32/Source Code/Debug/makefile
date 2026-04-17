################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (14.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include X-CUBE-AI/App/subdir.mk
-include Drivers/Utilities/Fonts/subdir.mk
-include Drivers/STM32F4xx_HAL_Driver/Src/subdir.mk
-include Drivers/BSP/STM32F429I_DISCO/subdir.mk
-include Drivers/BSP/Components/subdir.mk
-include Core/Startup/subdir.mk
-include Core/Src/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := STM32 AI MNIST Handwriting Recognition
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
STM32\ AI\ MNIST\ Handwriting\ Recognition.elf \

MAP_FILES += \
STM32\ AI\ MNIST\ Handwriting\ Recognition.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
STM32\ AI\ MNIST\ Handwriting\ Recognition.list \


# All Target
all: main-build

# Main-build Target
main-build: STM32\ AI\ MNIST\ Handwriting\ Recognition.elf secondary-outputs

# Tool invocations
STM32\ AI\ MNIST\ Handwriting\ Recognition.elf STM32\ AI\ MNIST\ Handwriting\ Recognition.map: $(OBJS) $(USER_OBJS) E:\Sem_2^(3rd_year)\Embedded\ Systems\Exp\ 8\Handwritten-Digit-Recognition-STM32-master\Handwritten-Digit-Recognition-STM32-master\Source\ Code\STM32F429ZITX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "STM32 AI MNIST Handwriting Recognition.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m4 -T"E:\Sem_2^(3rd_year)\Embedded Systems\Exp 8\Handwritten-Digit-Recognition-STM32-master\Handwritten-Digit-Recognition-STM32-master\Source Code\STM32F429ZITX_FLASH.ld" --specs=nosys.specs -Wl,-Map="STM32 AI MNIST Handwriting Recognition.map" -Wl,--gc-sections -static -L../Middlewares/ST/AI/Lib --specs=nano.specs -mfpu=fpv4-sp-d16 -mfloat-abi=hard -mthumb -u _printf_float -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

STM32\ AI\ MNIST\ Handwriting\ Recognition.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "STM32 AI MNIST Handwriting Recognition.list"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) STM32\ AI\ MNIST\ Handwriting\ Recognition.elf STM32\ AI\ MNIST\ Handwriting\ Recognition.list STM32\ AI\ MNIST\ Handwriting\ Recognition.map STM32\\ AI\\ MNIST\\ Handwriting\\ Recognition.elf default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
