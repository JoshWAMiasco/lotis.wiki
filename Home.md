# # LoTIS
# # Logger Terminal with IoT and SMS

Hi Developers!
I’m excited to share LoTIS, a project designed to log data and send notifications via SMS, while also providing basic automation for farm appliances.

****📖 Background****
We have a farm with layer chickens, and our daily routine involved manually recording the total egg harvest on paper.
To automate this process and stay informed remotely, I created LoTIS. It:
* * Automatically logs daily harvest data
* * Sends SMS notifications whenever needed
* * Eliminates the need for an internet provider in remote areas
* * Allows control of farm appliances like lights or other devices via a relay

LoTIS is designed to be simple, offline-first, and practical for real-world agriculture use.

****🛠 Hardware Overview****

The system is built with the following components:
* * ESP32-S3 – Main controller
* * SIM900 GSM Module – Sends SMS notifications
* * MicroSD Card Module – Stores logs
* * DS3231 RTC Module – Provides timestamps for each entry
* * Relay Module – Controls appliances such as lights or other farm equipment

****📱 Mobile Interface****

The interface is built with Flutter for Android devices. Key features:
Connects to the hardware via BLE (Bluetooth Low Energy)
Logs daily harvest data
Sends SMS to all mobile numbers defined in the configuration file on the SD card
Controls a relay to automate lights or other appliances
Provides a simple and intuitive interface for field use

****⚙️ Features****
* * Offline logging to SD card
* * SMS notifications for remote monitoring
* * Relay-based automation for lights or appliances
* * Minimal hardware and setup requirements
Easily customizable for other agricultural or IoT applications

🚀 Getting Started

You can try LoTIS yourself! Feel free to:
Fork this repository
Modify or expand the project for your own needs
Use it as a base for other IoT or agricultural automation projects

🎥 Demo




***
