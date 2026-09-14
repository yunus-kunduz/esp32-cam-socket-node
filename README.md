# ESP32-CAM Plug & Play Wi-Fi Camera (and the History of the Hidden Socket Cam)

This project is a two-phase hardware/software development utilizing the ESP32-CAM module. Initially designed as an offline "Hidden Socket Camera" for environments without Wi-Fi, the system was later transformed into a portable, plug-and-play "Live Stream Wi-Fi Camera" in its second phase.

## Repository Structure

The repository is divided into two main folders representing the development phases of the project:
* `Phase1_Offline_SD_Camera/`: Contains the custom C++ code for waking up every 10 seconds, taking a photo, and saving it to the SD card.
* `Phase2_WiFi_Live_Stream/`: Contains the configured `CameraWebServer` source code adapted for this specific hardware setup.
* `images/`: Contains the hardware assembly and progress photos.

## Phase 1: Offline Hidden Socket Camera (SD Card Recording)

The first version was designed as a completely hidden security solution for environments lacking Wi-Fi coverage. 

The system was embedded directly into a wall socket. To solve the power requirement and ensure stability in a confined space, a 5V 2A power adapter was stripped of its casing. The bare adapter circuit was connected directly to the Live (Phase) and Neutral wires inside the socket, while its 5V and GND output pins powered the ESP32 module.

**System Logic and Solved Problems:**
* **Power and Battery Issue:** Since the system drew power directly from the mains (220V to 5V), the hassle of dead batteries or recharging was completely eliminated.
* **Overheating Issue:** Instead of remaining constantly on, the device was programmed to wake up, capture a photo every 10 seconds, and go back to sleep. Being active for only about 5% of its total operational time solved potential overheating issues inside the tight socket enclosure.
* **Privacy and Internet Issues:** From the outside, it looked like a standard wall socket. It did not require Wi-Fi, saving all captured images directly to the onboard SD card.

**Encountered Limitations:**
Although the system worked flawlessly, capturing images in 10-second intervals and the physical necessity of disassembling the wall socket to replace a full SD card created an operational burden.

## Phase 2: Plug-and-Play Wi-Fi Live Stream Camera (Current Project)

To overcome the limitations of the first phase (SD card capacity and lack of remote monitoring), the project was shifted away from the hidden camera concept and transformed into a portable "product" that easily plugs into any standard wall outlet.

**Hardware Improvements:**
1. The unused metal prongs from the stripped adapter in the first project were soldered directly to the circuit, converting the device back into a standard plug form factor.
2. For safety and insulation, a custom cardboard enclosure was built over the inner circuit, which had already been wrapped in electrical tape.
3. Any remaining gaps were filled to increase mechanical durability, ensuring the device does not bend or flex when plugged in or pulled out of a socket.

**Software:**
Once the hardware was complete, the standard `CameraWebServer` project from the Arduino IDE was modified and uploaded to the ESP32.

**Advantages of the Second Phase:**
* **Live Monitoring:** Connected to the Wi-Fi network, the device now streams real-time, high-resolution video over the local network.
* **Portability:** As the product has a standard plug structure, it can be instantly deployed by plugging it into any outlet at home or in the office.
* **No More SD Card Hassles:** Since the footage is viewed in real-time via a web interface or recorded over the network, physical memory limitations are eliminated.

## Images
Hardware assembly and development process of the second phase:

1. [FTDI Programming and Connection Test](images/01_ftdi_programlama_baglantisi.jpeg)
2. [Adapter Circuit and ESP32 Power Test on Breadboard](images/02_adaptor_ve_esp32_guc_testi.jpeg)
3. [Soldering Adapter Prongs](images/03_lehimli_adaptor_bilesenleri.jpeg)
4. [Assembly and Electrical Tape Insulation](images/04_lehimleme_ve_izolasyon_asamasi.jpeg)
5. [Completed Plug-and-Play Camera Product](images/05_tamamlanmis_tak_cikar_kamera.jpeg)

## Author
**Yunus Kunduz**  
*Electrical-Electronics Engineering & Computer Programming*