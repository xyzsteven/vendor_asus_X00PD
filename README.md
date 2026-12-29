# Vendor files for the ASUS ZenFone Max M1 (X00P / X00PD)

Vendor blobs for the unofficial Nusantara Project Android 10 build. This is a copy of branch `10` of
[CorvusRom-Devices/vendor_asus_X00P](https://github.com/CorvusRom-Devices/vendor_asus_X00P) with its full history
and one changed file:

- `libmmcamera_interface.so` waited forever when `/data` is not encrypted. It accepted only `encrypted` and `unsupported`
  for `ro.crypto.state`; `unsupported` is now `unencrypted`. Two bytes differ, at offset 0x8a04.

It belongs in `vendor/asus/X00P` of the ROM source.

The blobs come from ASUS firmware made for the 3.18 kernel. They are the property of ASUS, Qualcomm and their
suppliers, are not covered by an open source license, and are only meant for use on this phone.

## Credits

- [CorvusRom-Devices](https://github.com/CorvusRom-Devices) and everyone in the commit history
- ASUS and Qualcomm
