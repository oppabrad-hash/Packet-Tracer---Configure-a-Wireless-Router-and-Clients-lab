# Packet Tracer - Configure a Wireless Router and Clients

Completed an introductory Cisco Packet Tracer lab: configuring a home wireless router, coaxial/Ethernet connections, DHCP, WPA2-Personal Wi-Fi security, IP addressing, and verifying wired/wireless client connectivity.

> **Packet Tracer Activity File:** [`Configure a Wireless Router and Client.pka`](<./Configure a Wireless Router and Client.pka>)
---

## Objectives
- **Part 1:** Connect the Devices
- **Part 2:** Configure the Wireless Router
- **Part 3:** Configure IP Addressing and Test Connectivity

## Background / Scenario
Your friend, Natsumi, heard that you are studying networking. She asked you to come over and help her connect her new home to the cable TV network. You need to connect the correct cables to the correct devices, connect devices to a home wireless router, and configure the router to provide IP addresses to network clients. Natsumi also wants you to setup a wireless LAN for her home network, so you will configure that as well.

---

## Instructions

### Part 1: Connect the Devices

#### Step 1: Connect the coaxial cables.
- In **Network Components**, click **Connections** (the lightning bolt).
- Select the **Coaxial** cable (blue zigzag icon).
- Connect **Cable Splitter Coaxial1** → **Cable Modem Port 0**.
- Connect **Cable Splitter Coaxial2** → **TV Port 0**.
- Click the **TV**, set **Status** to **ON**, and verify the TV program image appears.

#### Step 2: Connect the network cables.
- Select **Connections** → **Copper Straight-Through** (solid black line).
- Connect **Cable Modem Port 1** → **Home Wireless Router Internet port**.
- Connect **Office PC FastEthernet0** → **Home Wireless Router GigabitEthernet 1**.
- Connect **Bedroom PC FastEthernet0** → **Home Wireless Router GigabitEthernet 2**.

---

### Part 2: Configure the Wireless Router

#### Step 1: Access the home wireless router GUI.
- On **Office PC** → **Desktop** → **IP Configuration**, select **DHCP**.
- Verify the IPv4 address starts with `192` (use **Fast Forward Time** if needed).
- Note the **Default Gateway** IP address.
- Open **Web Browser**, enter the Default Gateway IP in the URL box, and click **Go**.
- Log in with default credentials: **admin** / **admin**.

#### Step 2: Configure basic settings.
- Under **Setup** → **Network Setup**, set **Maximum Number of Users** to `10` and click **Save Settings**.
- Under **Administration**, change the password to `MyPassword1!` and click **Save Settings**.
- Re-authenticate with **admin** / `MyPassword1!`.

#### Step 3: Configure a wireless LAN.
- Under **Wireless**, enable the **2.4 GHz** network.
- Change the **Network Name (SSID)** from `Default` to `MyHome` and click **Save Settings**.
- Under **Wireless Security**, select **WPA2 Personal** for the **2.4 GHz** network.
- Enter the **Passphrase**: `MyPassPhrase1!` and click **Save Settings**.
- Close the Web Browser.

---

### Part 3: Configure IP Addressing and Test Connectivity

#### Step 1: Connect the laptop to the wireless network.
- On **Laptop** → **Desktop** → **PC Wireless** → **Connect**, select **MyHome** and click **Connect**.
- Enter the Pre-shared Key: `MyPassPhrase1!` and click **Connect**.
- Under **Link Information**, confirm: *"You have successfully connected to the access point"*.
- Check **More Information** to verify the IP starts with `192`.
- Open **Web Browser** and verify `skillsforall.srv` loads.

#### Step 2: Test connectivity from the Office PC.
- On **Office PC** → **Desktop** → **Web Browser**, load `skillsforall.srv` to verify wired internet connectivity.

#### Step 3: Configure the bedroom PC.
- On **Bedroom PC**, open **IP Configuration**, select **DHCP**, and verify the IP begins with `192`.
- Open **Web Browser** and verify `skillsforall.srv` loads.

---

## Summary of Configuration Values

| Setting | Value |
| :--- | :--- |
| Router Default Login | `admin` / `admin` |
| Maximum DHCP Users | `10` |
| New Admin Password | `MyPassword1!` |
| 2.4 GHz SSID | `MyHome` |
| Wireless Security | `WPA2 Personal` |
| Wi-Fi Passphrase | `MyPassPhrase1!` |
| Test Website | `skillsforall.srv` |

---

## Screenshots

### Topology / Overview
![Cisco Topology](./cisco.JPG)

### Lab Steps & Verification
![Screenshot 2](./2.JPG)
![Screenshot 3](./3.JPG)
![Screenshot 4](./4.JPG)
![Screenshot 5](./5.JPG)
![Screenshot 6](./6.JPG)
![Screenshot 7](./7.JPG)
![Screenshot 8](./8.JPG)

---

---

## Attribution & Disclaimer
- Lab instructions, topology design, and the original `.pka` activity template are the property of **Cisco Systems, Inc. / Cisco Networking Academy**.
- This repository documents my completed student work, configuration steps, and verification screenshots for educational/portfolio purposes only.
- This is not an official Cisco publication and is not affiliated with or endorsed by Cisco.

*© 2017 - 2022 Cisco and/or its affiliates. All rights reserved. Cisco Public*

