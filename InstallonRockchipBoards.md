## Install on Radxa Rock5A
For installation instructions please see: [Install on SD card](InstallSDcard)

## Install on Radxa Rock5B
Rock5B don't have SD card only eMMC. For flashing we need to use rkdeveloptool provided by Rockchip.
### Flashing to eMMC
1. clone [https://github.com/rockchip-linux/rkdeveloptool.git](rkdeveloptool) repo
2. apply following patch in order to be able to compile
3. build binary `cd rkdeveloptool ./configure && make -j $(nproc)`
4. download [bootloader](https://dl.radxa.com/rock5/sw/images/loader/rock-5b/release/rk3588_spl_loader_v1.15.113.bin)
5. enter [maskrom](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/maskrom/linux#enter-to-maskrom)
6. run following
```
./rkdeveloptool ld
./rkdeveloptool db rk3588_spl_loader_v1.15.113.bin
./rkdeveloptool wl 0 <path to pantavisor-remix-rock-5b.rootfs.wic image>
./rkdeveloptool rd

```
7. when don reboot board

### Flashing to SD card
For installation instructions please see: [Install on SD card](InstallSDcard)
