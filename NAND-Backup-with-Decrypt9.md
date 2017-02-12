This little guide will show you how to create a backup of your NAND using [Decrypt9](https://github.com/d0k3/Decrypt9WIP).

It's assumed that you are already in Decrypt9 menu. If that's not the case use the method that works for you to boot it.

1. Navigate to `SysNAND Options` from the main menu and press (A) to select it.
2. Select `SysNAND Backup/Restore...` on the next menu
3. Finally select `NAND Backup (min size)` and give it a name (you can switch names using the D-Pad)
4. Press (A) to perform the backup and let it finish. It may take some time, also, you may be prompted to enter a button sequence to confirm the operation.

Once you have dumped your NAND it's a good time to check it's fine. You should check if the size of the file (the one that doesn't ends with `.sha`) matches one listed [here](https://github.com/Plailect/Guide_RedNAND/wiki/NAND-Size).

Alternatively, if you came here from my Magic9 Tool the backup integrity will be checked automatically by the tool itself. Just press `SELECT` on the device, remove the SD Card and insert it on the computer.