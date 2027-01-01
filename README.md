# STM32L152RE Bare-Metal LED Blink
## Hardware & Tools
- **Board:** STMicroelectronics NUCLEO-L152RE (`STM32L152RET6`, Arm Cortex-M3)
- **Pin Used:** `PA5` (`LD2` onboard green LED)
- **IDE / Toolchain:** STM32CubeIDE 2.3.0 (`arm-none-eabi-gcc`)
- **Connection:** Mini-USB to onboard ST-LINK/V2-1 (`CN1`)
## Build & Flash
1. Open **STM32CubeIDE** and select **File → Import → General → Existing Projects into Workspace**.
2. Select this repository folder and click **Finish**.
3. Click **Build** (hammer icon) to compile.
4. Connect the NUCLEO-L152RE via Mini-USB and click **Run**.