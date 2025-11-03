# Project Overview


## Overview

- Create an secure image were U-boot will check the signature of the image if it matches then boot
- Update the kernal image with over the air that boots along with the U-boot

<img width="553" height="716" alt="Screenshot from 2025-11-02 19-25-28" src="https://github.com/user-attachments/assets/7193e6ee-ab4c-47a4-a430-02b6365fb10c" />

### Goals
1. Build a secure, reliable Yocto-based Linux image for Raspberry Pi that boots only verified, signed firmware and kernel using U-Boot verified boot (FIT+RSA).

2. Implement an Over-The-Air (OTA) update mechanism that allows the device to safely receive, verify, and install firmware updates without manual intervention.

3. Demonstrate a full secure boot + OTA pipeline across multiple updates, showcasing real-world applicability for embedded systems in IoT, industrial, or consumer devices.

### Motivation
In today’s connected world, embedded devices such as Raspberry Pi-based systems are increasingly used in critical applications, from industrial automation to smart homes, making the security and reliability of firmware updates essential. Traditional update mechanisms are often prone to errors or malicious tampering, which can compromise system safety and data integrity. Our project addresses this challenge by integrating U-Boot verified boot with secure OTA updates, ensuring that only trusted software runs on the device. By automating update delivery while maintaining verification and rollback capabilities, the system becomes robust, secure, and user-friendly, providing hands-on experience with modern embedded security practices and preparing us for real-world deployment scenarios.


## Target Build System
This project uses Yocto as the build system.


## Hardware Platform
This project uses Raspberry Pi 4 Model B as the hardware platform source from E-store

## Open Source Projects Used
N/A

## Previously Discussed Content
The knowledge of building a system using yocot and adding device driver to image from previous assignments.


## New Content
- Implementing U-boot 
- Kernel image update over the air


## Shared Material
N/A

## Source Code Organization
- Yocto Repository will be hosted at [yocto repo](https://github.com/VrushabhGadaCU/Yocto_Repo) 
- OTA code repo [repo](https://github.com/VrushabhGadaCU/OTA_KERNAL)   

## Group Overview

**Team project members:**  

- Vrushabh Ramesh Gada 
    -  Base Image
    -  U-Boot implementation
- Bhavya Saravanan
    - Server setup
    - OTA implementation

## Schedule Page

[Schedule](https://github.com/users/VrushabhGadaCU/projects/2/views/1?groupedBy%5BcolumnId%5D=234617497) 

Welcome to the final-project-assignment-OTA-SecureBoot wiki!
