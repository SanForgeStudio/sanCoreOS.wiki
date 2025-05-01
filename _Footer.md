# 🧠  Welcome to the sanCore WIKI

# Welcome to the official sanCore WIKI!
This is your go-to guide for everything related to sanCore OS — from installing the COSMOS system to running sanCore on real hardware devices.

## 📦  What is sanCore?

sanCore is a custom-built operating system developed using the COSMOS framework in C#. It is lightweight, educational, and modular — designed to help developers understand low-level OS concepts while experimenting with high-level C# code.

## 🚀 Getting Started

### Prerequisites

Before you begin, make sure you have the following installed:

- [Visual Studio 2022 or later](https://visualstudio.microsoft.com/)
- .NET SDK (preferably .NET 6 or 7)
- COSMOS extension (via Visual Studio Marketplace or [COSMOS GitHub](https://github.com/CosmosOS/Cosmos))


## 🛠️ Installing COSMOS

1. Open Visual Studio.

2. Go to Extensions > Manage Extensions.

3. Search for Cosmos and install the COSMOS User Kit.

4. Restart Visual Studio.


## 💻 Running sanCore on Real Hardware


### ISO Boot via USB

1. Build your COSMOS project to generate an .iso file.

2. Use [Ventoy](https://www.ventoy.net/en/download.html)to burn the ISO to a USB stick without formatting your USB all the time.

3. Plug the USB into your target device.

4. Boot and select the USB drive from your BIOS boot menu.


**For extra help watch our tutorial video:**
[YouTube Link]()


🧪 # Debugging & Virtual Machines

For safe testing, use:

    VMware (recommended)

    VirtualBox

    QEMU

    sanCore is designed to be fast and boot-friendly in virtual environments.