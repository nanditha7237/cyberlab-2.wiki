# (A) ARP POISONING

- Also known as **ARP spoofing**.
- It is a **Cyber Attack technique** .
- Involves manipulating the Address Resolution Protocol (**ARP**).
- It tricks the network devices into sending data to the attacker instead of the original/actual/intended recipient.
- ARP is a protocol used to map an IP address to a physical (MAC) address on a local network.
- It's an attack against an **Ethernet** or **Wi-Fi** network to get between the **Router** and the **Target User**.
- Sensitive information like **Passwords** can be retrieved using ARP Cache Poisoning Attack.

##  **(1)** Open KALI LINUX
  - Search for **ETTERCAP** in the Applications.
  - Select **ettercap-graphical**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/cbc08480-c460-416e-9192-7f81b2b37b47)

##  **(2)** ETTERCAP

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/d4856192-ac1e-4f7b-ab46-ca7019cd89bf)


  ### (a) Configuration

  - You can configure the **SETUP**.
  - I'm selecting **eth0** as it's my **Primary Interface**.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/d9b4267d-b2ea-4a0f-8bd7-b41a9d9f6de9)

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/852a8be2-2f68-4879-b7b5-762e560bf251)

  ### (b) ACCEPT

  - After Configuring, **ACCEPT** and then it starts sniffing.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/f203bfa1-b0f4-4606-8da9-e2d61c14a2c0)

  ### (c) SCAN

  - Select **SCAN FOR HOSTS**.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/1a8f68d6-8036-4917-b921-dd24dbedf421)

  ### (d) HOST LIST

  - Click on **HOST LIST**.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/b9ee6f89-77c3-493c-b753-88564e3d9605)

  ### (e) ADD TARGETS

  - Add the Required Target to **Target-1** and **Target-2**.
 
![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/97e31977-6c77-4b0f-86fe-3c55a77efb66)

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/8e32687a-5221-457a-ae77-7e3c2087a27d)

  ### (f) CURRECT TARGETS

  - Now we can look at the **current TARGETS** from the **ETTERCAP** Menu

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/15f4fc18-56cd-4e3b-b32d-2f4fe366b36d)

  ### (g) ARP POISONING 

  - Select **MITM Menu** > **ARP Poisoning** 

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/21a0da81-70e8-4369-a9d3-06fe6321ce55)

  ### (h) ACCEPT

  - Select the required options and click on **OK**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/5aec7de9-54a1-48da-b7fb-465c1c49f241)

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/1c6500a5-38dd-4ec2-9707-ca966ec96a52)

  ### (i) WEBSITE (NOT SECURE)

  - Now we can go to a **Website** that is **NOT SECURE**, and try to give the **LOGIN CREDENTIALS**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/d24f73a0-e95a-4366-a435-ad8fbd6cce2b)

  ### (j) LOGIN

  - After we click on **LOGIN**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/24b5bab8-c626-4829-a681-b2b21bd6d066)

  - Giving another **Credentials**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/9e2268c8-574c-4bdb-a702-10124bcf36d4)

  - We can also observe in the **WIRESHARK Tool**, the packets being captured : 

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/f1808de2-becc-420d-9655-992b1ec8b872)

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/8027820d-a76e-49f7-b374-f7a29f84ca3e)

  ### (h) DATA COLLECTED

  - This is the **Data** that have been Collected :

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/3e708f2b-fcdd-4166-b47b-a3475ff9295c)

## **(3)** Sniffing From MOBILE DEVICE

  - Select the IP ADDRESS of the MOBILE and the GATEWAY Address.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/8a71f93c-d38e-418e-9135-ef32e555c709)

  - Start the **ARP POISONING** as mentioned earlier, and we can observe it also captures the Data from my **SAMSUNG DEVICE**.
    - Starting by Selecting the **Targets**
      - Target : **MOBILE**
![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/173cb83c-e9a3-4cde-9e5b-e9e544e95274)

  - From Mobile Device, open **VULNWEB.COM** and give the **LOGIN CREDENTIALS** 

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/7afa9215-d59d-4995-8c36-bbca2d385912)

  - We can use **WIRESHARK TOOL** to capture the packets.
  - Also in the **ETTERCAP TOOL**, we can observe the **CREDENTIALS**.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/344d98d7-4d02-422c-9748-4418e4cdf5d2)

 

***

# (B) DENIAL OF SERVICE (DOS) 
      - Using ARP Cache Poisoning attacks

  - About **DOS** : 

    - **Denial of Service (DoS)** attack is a malicious attempt
    - **Disrupts** the normal functioning of a targeted system, service, or network, rendering it temporarily or indefinitely unavailable.
    - Disrupting the target's resources, such as bandwidth, processing power, or network connectivity, to make it **unavailable** to legitimate users.
    - **Flood** the target with a high volume of traffic, consuming its available resources and causing a slowdown or complete outage.
    - **Mask** the source of the attack by using forged or spoofed IP addresses, making it challenging to trace the origin.

  - **DOS**

    - **Cyber Attack**
    - **Renders** the Service **Inaccessible**.
    - **Floods** the **Target** with **traffic**.
    - Sending it information that **triggers** a **crash**.
    - Flood attacks occur when the system receives **too much traffic** for the server to **buffer**.
    - Causes the service to **slow down** and **stop**.

  - Now : **ETTERCAP** 

    - Open **Ettercap**
    - **Configure** the required Setup 
    - Select **Accept**
    - **Stop** the Sniffing
    - **Scan** for the HOSTS
    - Go to **HOST LIST**
    - Select **Victim's IP Address**
    - **Add** the HOST to the **Target**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/30826a08-d25c-4ea2-a25c-5e9961e7bd91)

  - Now : **Ettercap Menu**

    - Go to **Ettercap** Menu
    - Select **Pluggins**
    - Select **Manage Pluggins**
    - Select `dos_attack` (Double Click)
 
![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/fa92ca09-1e93-48bd-a685-9ab8f36a121f)

  - Now : **MITM Menu**

    - Go to **MITM Menu**
    - Select **ARP** Poisoning
    - Click **OK**
    - Also **Start** Sniffing
 
![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/392244f4-1616-40fb-b665-07c9e2d5e0df)

  - Now try accessing any Website from the Victim's Side : `google.com`
    - **NOT SECURE**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/71a394b9-b2c6-425e-b557-c2220be1e3c9)

  - When DOS is **not Implemented** or when its **deactivated**...

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/7f7d1b1a-ebad-415c-acb7-dc40fd3bdf5b)


***

# (C) DNS SPOOFING
    - Attack using ARP Cache Poisoning Attacks

  - About DNS Spoofing

    - Also known as **DNS cache poisoning**
    - **Cyber-attack** technique 
    - Attacker provides **false** DNS (Domain Name System) information to a DNS resolver. 
    - It **Redirects** or intercept network traffic
    - Leads users to **malicious** websites or compromising their communication. 

  - Open : `/etc/ettercap/etter.conf` file.
    - Change the values of : 
      - **ec_uid = 0**
      - **ec_gid = 0**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/274e2b9b-cc9f-4139-8220-7d1987d8025f)

    - Remove the # from the below lines :

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/cfbe307b-3884-4b66-ab5f-75eb79cbfcac)

  - Open : `/etc/ettercap/etter.dns` file.
    - Add the below 2 :
      - **Website Domain Name** .
      - Your (**Attacker**) **IP Address**.

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/4cab580c-d7b1-491a-81f2-ae97eaade3c5)

  - **Save** the File.
  - **Start** the Server.
    
![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/816fcd05-27fb-497f-8fab-aba4417350ab)

  - Check whether the website is working : `bepractical.tech`
    - **Victim's Side**

![Screenshot 2024-01-18 233336](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/6745a2a0-36d7-4ad5-b191-85170ddfdcc8)

  - Check the Localhost : `localhost/`
    - **Kali Linux**

![Screenshot 2024-01-18 235156](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/798ce98a-3ed6-43fe-8ea6-b38ff33b0e94)

  - Now : **ETTERCAP** 

    - Open **Ettercap**
    - **Configure** the required Setup 
    - Select **Accept**
    - **Stop** the Sniffing
    - **Scan** for the HOSTS
    - Go to **HOST LIST**
    - Select **all HOSTS**
    - **Add** the HOSTS to the **Target**

![Screenshot 2024-01-18 233840](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/5e0d38b8-3703-4e5a-bdfc-aa7178313924)
 
  - Now : **Ettercap Menu**

    - Go to **Ettercap** Menu
    - Select **Pluggins**
    - Select **Manage Pluggins**
    - Select `dns_spoof` (Double Click)

![Screenshot 2024-01-18 234112](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/4779406c-4a5e-46b6-8829-83ad27b43238)

  - Gets **Activated**

![Screenshot 2024-01-18 234340](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/4892fd68-4774-4ce3-b7e1-8b286b15c17e)

  - Now : **MITM Menu**

    - Go to **MITM** Menu
    - Select **ARP** Poisoning
    - Click **OK**

![Screenshot 2024-01-18 234606](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/841fdaec-91d0-43bd-a8c6-70f9fa69001a)

  - Now : **Sniffing**

    - Start **SNIFFING** by selecting the `start sniffing` button

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/6b5d4561-ff67-4c5e-8052-cc3184b0568f)

  - Now : **Domain**
    - Open the **Domain** : `bepractical.tech`

![Screenshot 2024-01-18 234937](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/c21f76ee-9ab6-48f3-8b00-7e9174924d82)

  - Now : **Ettercap**
    - Open Ettercap : 

![Screenshot 2024-01-18 235354](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/cde67343-acb7-4578-b8e0-156c39661faf)




***
  - Try with **Another** Domain Name

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/6ef138a1-9a93-47f6-88e8-8862612213e2)

  - Now Check : `vnanditha.com`

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/1be9c6fa-82a5-4a52-beaf-dda9ffc56ae4)

  - Now Check : **Ettercap**

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/8409a8e4-7012-429e-8f15-ad0e58684a00)

  - Stop MITM Attack

![image](https://github.com/NANDITHA90/CYBER-LAB-3/assets/85455463/0b257334-10a9-4883-a28d-9276f46b38c3)


***

