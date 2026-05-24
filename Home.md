# Welcome to the DIY Flipper PCB wiki!
<img width="900" alt="flipperpcb1 5" src="https://github.com/user-attachments/assets/96f779ae-a87b-40ed-99d7-eb5f92cd91e9" />

It describes all the features of each board version, includes assembly instructions with pictures, includes a description of issues, and also includes a component list for each version, allowing you to build your own Flipper even if you have an older board.

## Preparation for assembly
### Preparing the screen
Without any modifications, the screen will not fit into the original case, so you will need to cut off a small part of the top of the header as shown in the photo.
<img width="500" alt="st7565" src="https://github.com/user-attachments/assets/d9947896-1305-431e-9234-55e052cd7c48" />
### Preparation of STM32
First, flash your board so that you don't have to deal with it in the future, and also to fully test its functionality.
### Step 1. Creating the OTP area of ​​the microcontroller.
The OTP area of ​​the microcontroller contains information about the name, case color, region, and other auxiliary information, such as the hardware version, firmware, flipper assembly timestamp, and so on, but here we are only interested in the name, case color, and region.

Before following all the steps below, download and install [Python](https://www.python.org/).

Clone the Flipper Zero firmware repository:
```bash
git clone https://github.com/flipperdevices/flipperzero-firmware --recursive
```
Then open the terminal in the `scripts` folder, since the official OTP generator requires several libraries to work, we will download them:
```bash
pip install colorlog
```
After installing the library, let's start generating. Copy this command and replace `Color` and `Flipper's Name` with your own values. Keep in mind that there are three colors: `white, black, and transparent`. You can enter any name up to eight letters long, and it must be in English:
```bash
otp.py generate --version $((0x0c)) --firmware $((0x07)) --body $((0x09)) --connect $((0x06)) --display "mgg" --color "Color" --region "world" --name "Flipper's Name" otp
```
### Step 2. Flashing the OTP area and the main firmware.
Download and install `STM32CubeProgrammer`. This step will complete the OTP process.
Take the `otp_first.bin` file and flash it to the connected board at address `0x1FFF7000`, then flash `otp_second.bin` to address `0x1FFF7010`.
Next, download `qFlipper`. If `STM32CubeProgrammer` is open, close it. Connect the board and flash the regular, unmodified firmware. `QFlipper` will crash, which is normal. Restart `qFlipper` and flash [Unleashed](https://github.com/delphus-dev/unleashed-cgu6/releases) or [Momentum](https://github.com/GthiN89/FuckingCheapFlipperZero-DIY-Flipper-zero-The-real-on/raw/refs/heads/dev/LATEST%20BINS/flipper-z-f7-full-mntm-dev-c176524f.dfu). Unleashed is much better for PCB work.
### Step 3. Soldering the headers
Solder the headers circled in red and tin the pins, but do not solder the ones circled in green.

<img width="425" alt="Снимок экрана 2026-05-21 в 15 56 28" src="https://github.com/user-attachments/assets/3d2d73b7-9dfd-465a-8044-6231080e8023" />

### Preparation is complete. Proceed to the instructions for your specific board.


> [!WARNING]
> Please strictly follow the instructions for your specific board version. There are significant differences between each board, and if you don't follow the instructions, the board will likely not work.