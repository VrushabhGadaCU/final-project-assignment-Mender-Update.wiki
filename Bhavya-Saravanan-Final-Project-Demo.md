
## **Overview**

This project implements a secure Over-the-Air (OTA) update system for Raspberry Pi 4 devices using the Mender framework. A custom Linux distribution is built with the Yocto Project, featuring an A/B dual root-filesystem layout that enables safe and atomic system updates.

During an update, the new firmware image (which includes the kernel, root filesystem, and supporting components) is written to the inactive partition while the device continues running on the active one. After reboot, U-Boot boots from the updated partition and performs health checks. If the update fails or the system becomes unstable, U-Boot and Mender automatically roll back to the previous working image, preventing corruption or device bricking.

To enhance security, the project integrates Mender’s artifact signature verification. Update artifacts are cryptographically signed using a private key, which is securely held by the development or CI system. The corresponding public key is embedded in the device image and used during updates to verify the authenticity and integrity of each artifact. This ensures that only trusted and untampered firmware can be installed on the device.

## Video Outline
[Video](https://drive.google.com/file/d/1CuWFCRGBTiwA1-CZm61z2_ZEHwCH5ygq/view?usp=sharing) [video length is a little long(need to show everything without clipping)as it will take time to reboot the new image, and a shorter version of this video is in my teammate's page demo video]
- Block Diagram Explained
- Code Explained
- Mender Client and Server Handling
- OTA Process Explanation

## **Contribution**

1. Mender Server Deployment & Configuration:
   Set up the Mender server (hosted or local), managed device registration, and configured the backend required for OTA deployments.

2. Mender Client Integration in Yocto:
  Enabled and configured the Mender client in the custom build by creating the necessary configuration files, device-specific identity files, and update modules.

3. OTA Workflow Implementation:
   Created custom update artifacts, uploaded them to the Mender server, and managed deployments. Ensured devices successfully switched partitions and completed updates without failure.

4. Update Verification & Testing:
   Verified OTA success through partition state checks, artifact name changes, and rollback testing. Confirmed that the system correctly performs updates end-to-end and reverts safely when required.

## **Challenges**

1. Mismatch Between Meta-Mender Community Layers and Yocto Kirkstone U-Boot Version:
One of the major challenges was the version incompatibility between the meta-mender-raspberrypi community layer and the U-Boot version provided by Yocto Kirkstone. The community layer expected an older U-Boot revision, which caused build failures and incompatibility errors. After multiple attempts, the issue was resolved by switching to the official meta-mender-core Raspberry Pi support repository, which aligned with the Kirkstone branch and provided stable integration for the A/B update workflow.

2. Mender Client Configuration & Integration Complexity:
Enabling the Mender client inside the custom Yocto image required several layers of configuration—device identity files, server connection parameters, partition layout verification, and rootfs configuration entries. Getting all of these aligned so that the device correctly registers, polls the server, downloads artifacts, and responds to deployments was challenging. Multiple build–flash–test cycles were needed before the client functioned reliably without registration or update failures.

## **Lessons Learned**

1. Gained a strong understanding of how the Mender OTA pipeline works end-to-end, including configuring the Mender client, preparing device-side settings, and ensuring the server–client communication flow operates correctly.

2. Learned how to work with Yocto custom layers—adding, modifying, and debugging them—while understanding how layer priorities, recipes, and configuration fragments impact the final image.

3. Improved debugging skills related to version mismatches across layers, especially identifying incompatibilities between community repositories and Yocto branches, and selecting the correct upstream sources.

4. Understood the importance of testing OTA updates in stages—image generation, artifact upload, deployment scheduling, partition validation—and verifying update behavior systematically for reliability and rollback safety.