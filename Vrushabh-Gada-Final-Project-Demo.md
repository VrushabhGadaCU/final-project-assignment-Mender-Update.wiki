**Vrushabh Gada Final Project Demo**
## Demo Video
[Video](https://drive.google.com/file/d/1VwIAHuHhnTEy4mI_JyF2RSm1vaQGG0CI/view?usp=sharing)
- Successful update
- Fail to update unsigned image


## **Project Overview**

This project implements a secure Over-the-Air (OTA) update system for Raspberry Pi 4 devices using the Mender framework. A custom Linux distribution is built with the Yocto Project, featuring an A/B dual root-filesystem layout that enables safe and atomic system updates.

During an update, the new firmware image (which includes the kernel, root filesystem, and supporting components) is written to the inactive partition while the device continues running on the active one. After reboot, U-Boot boots from the updated partition and performs health checks. If the update fails or the system becomes unstable, U-Boot and Mender automatically roll back to the previous working image, preventing corruption or device bricking.

To enhance security, the project integrates Mender’s artifact signature verification. Update artifacts are cryptographically signed using a private key, which is securely held by the development or CI system. The corresponding public key is embedded in the device image and used during updates to verify the authenticity and integrity of each artifact. This ensures that only trusted and untampered firmware can be installed on the device.

## **Contribution**
1.	Base Image Development:
Built the complete Yocto-based base Linux image for Raspberry Pi 4, integrating all required layers and configuring machine settings to support Mender OTA.
2.	WiFi Integration and Configuration:
Enabled and validated wireless network connectivity on the custom Yocto build, ensuring the device can communicate with the Mender server for updates.
3.	U-Boot & Bootloader Setup:
Configured U-Boot for A/B partition support, rollback logic, and proper handoff to the Mender client, ensuring safe and reliable boot transitions during OTA.
4.	Artifact Signature Verification Setup:
Implemented Mender’s signing mechanism by generating keys, embedding the public key into the image, and verifying that signed artifacts are correctly authenticated by the device.

## **Challenges**
1.	Enabling WiFi Support in the Yocto Build:
Bringing up WiFi on the Raspberry Pi 4 within a custom Yocto image was a significant challenge. The default build did not include the necessary Broadcom WiFi firmware, causing the interface to remain undetected. After debugging the boot logs and researching hardware dependencies, the correct firmware package was identified and added to the image, enabling stable wireless connectivity essential for OTA updates.
2.	Bootloader Verification Limitations & Implementing Signing Logic:
An initial attempt was made to integrate U-Boot-level RSA verification for Raspberry Pi, but the Pi’s proprietary bootloader does not expose the full open-source verification path. After exploring multiple approaches—including FIT signatures and secure-boot-like extensions—he shifted to implementing Mender’s artifact signature verification instead. This ensured secure updates by verifying that only artifacts signed with the matching private key are accepted and installed by the device.

## **Lessons Learned**
1.	Gained deeper knowledge of Yocto image customization by enabling WiFi support, identifying missing firmware, and understanding how hardware-specific drivers are integrated into a Linux distribution.
2.	Learned about Raspberry Pi’s unique bootloader limitations and explored different secure-boot-style approaches (FIT images, U-Boot verification paths) before implementing Mender’s artifact signing mechanism as a practical security solution.
3.	Developed a strong understanding of how Mender performs cryptographic artifact validation using private–public key pairs, and how this protects the update pipeline from unauthorized firmware.
4.	Improved practical skills in building stable embedded Linux images, resolving dependency issues, and validating that the system boots correctly and connects over wireless networks for OTA operation.
