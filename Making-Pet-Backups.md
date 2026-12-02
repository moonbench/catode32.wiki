>[!note]
>Your pets are important so Catode32 provides multiple ways to prevent losing your pet.
>
>In addition to the backup system in this post, the device also automatically staggers its save data so that it should be possible to recover a pet even if one of the saves ends up somehow corrupted.
>
>The details in this post are an _additional_ level of reassurance, and they give you the ability to move a pet between devices and to move a pet between a hardware device and the desktop simulator.

## Backing Up and Moving Your Cat

`catode32-savetool` copies a device's save to a file and back over USB, using `espflash`. Use it to keep a backup off the device, move your cat to another board, or clone it.

```bash
cargo savetool export my-cat.bin   # device -> file
cargo savetool inspect my-cat.bin  # show the cat, world and snapshots in a file
cargo savetool import my-cat.bin   # file -> device
```

Add `--port /dev/ttyACM0` to choose the serial port. The `cargo savetool` alias builds for Linux; on a Mac run `cargo run -p catode32-savetool --target aarch64-apple-darwin -- export my-cat.bin` (or `x86_64-apple-darwin`).

- The file holds the whole save partition: the pet and the world (clock, weather, plants, scores, places), with every snapshot the device keeps for recovery.
- Exporting restarts the device, so anything since its last save is lost. Save first with Debug > Save, or Debug > Power > Reboot (which saves).
- Importing always backs up what's already on the device to `catode32-backup-<time>-before-import.bin` first, asks before writing, and checks the write before restarting. To undo an import, import that backup.
- Export files are the same format as the desktop emulator's `catode32-save.bin`. Copy an export over that file to play the cat on your computer, or import a desktop save onto a device.
- An imported cat keeps its friends list but not Bluetooth pairings; pair the remote again on the new board.
- A save the firmware can't read is still exported as-is, so you can keep it before erasing it from the recovery screen.

