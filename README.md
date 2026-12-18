# UZ801 WCN36XX MFP / WPA3 Driver

## Original work and acknowledgements

This repository is an independent integration and hardware
validation project. It does not claim authorship of the
original WCN36XX driver or WPA3/MFP patches.

Special thanks to:

- Eugene Krasnikov and the Linux wireless community:
  original WCN36XX driver development.
- Vladimir Bely: original three-patch MFP (802.11w) series,
  published in December 2026.
- MSM8916 Mainline developers: Qualcomm MSM8916 kernel support.
- postmarketOS developers: original Linux 6.6 kernel packaging.
- OpenStick developers: Linux support for LTE USB routers.

### Original project references

- WCN36XX:
  https://wireless.docs.kernel.org/en/latest/en/users/drivers/wcn36xx.html

- Original MFP patch series:
  https://lore.kernel.org/linux-wireless/20261201232054.412368-1-vlwwwwww@gmail.com/

- Alternative patch archive:
  https://lore-kernel.gnuweeb.org/linux-wireless/20261201232054.412368-1-vlwwwwww@gmail.com/

- MSM8916 Mainline:
  https://github.com/msm8916-mainline/linux

- postmarketOS:
  https://postmarketos.org/

- OpenStick UZ801:
  https://openstick.org/boards/uz801/

### Contribution of this repository

Francisco Martins (GitHub: polpas):

- Integration of the original MFP patches into Linux 6.6.
- ARM64 cross-compilation using GCC 13.3.0.
- Hardware testing on UZ801 v3.0 with OpenStick Debian.
- WPA3-Personal authentication and MFP validation.
- WPA2/WPA3 transition-mode configuration.
- Permanent installation and reboot validation.
- Reproducible build configuration and release packaging.

All original authorship, Signed-off-by records, copyright
notices and upstream licenses are preserved.

This is an unofficial experimental build.


Experimental WPA3-Personal and IEEE 802.11w Management
Frame Protection support for the Qualcomm MSM8916-based
UZ801 LTE USB router.

## Tested platform

- Hardware: UZ801 v3.0
- OS: OpenStick Debian
- Kernel: 6.6.0-msm8916
- Architecture: ARM64
- Compiler: GCC 13.3.0
- Tested by: Francisco Martins
- Test date: 2026-12-18

## Upstream credits

Linux source:
https://github.com/msm8916-mainline/linux

Base tag: v6.6-msm8916

MFP patch series authored by Vladimir Bely:
https://lore.kernel.org/linux-wireless/20261201232054.412368-1-vlwwwwww@gmail.com/

Alternative archive:
https://lore-kernel.gnuweeb.org/linux-wireless/20261201232054.412368-1-vlwwwwww@gmail.com/

The three patches were applied to the Linux 6.6 MSM8916
source without textual conflicts.

## Validation

- ARM64 kernel and module compilation: PASS
- Temporary module loading: PASS
- Access point operation: PASS
- WPA3-Personal authentication: PASS
- Management Frame Protection: PASS
- WPA2/WPA3 transition configuration: PASS
- WPA2-only client interoperability: not yet verified

## Compilation

Clone the upstream v6.6-msm8916 kernel tag.
Apply the included patches using git am.
Copy the supplied kernel configuration to .config.

Build using:

    make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig

    make -j8 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= Image modules

The resulting driver is located at:

    drivers/net/wireless/ath/wcn36xx/wcn36xx.ko

See BUILD-INFO.txt for exact revisions and compilation
metadata.

## Compatibility warning

This is an experimental kernel module, tested on one
UZ801 v3.0 device. Matching kernel release strings
alone do not guarantee binary compatibility.

Preserve the original module before installation.

Do not force-load this module on incompatible kernels.

## Licensing

Original source files and patches retain their respective
copyright notices, authorship and upstream licenses.
The complete patched kernel source is supplied as a
release asset.

## Installation

Verify the SHA256 checksum and confirm the target kernel
and module vermagic before installation.

Keep the original driver in its existing location.

Install the verified module into:

    /lib/modules/6.6.0-msm8916/updates/wcn36xx.ko

Run depmod -a and verify that modinfo resolves to the
updated module before rebooting.

## Rollback

Remove only the experimental module from the updates
directory, run depmod -a and reboot.

Restore WPA2-only hotspot configuration if necessary.

## Known limitations

A kernel scan-completion warning was observed while
unloading the original driver during live replacement.

WPA3-Personal authentication and MFP were verified
on one UZ801 v3.0 device. Compatibility with other
hardware or kernel builds is not guaranteed.

This release contains no proprietary modem firmware.
