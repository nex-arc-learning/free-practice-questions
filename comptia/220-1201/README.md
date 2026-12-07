[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA 220-1201: A+ Core 1 — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/220-1201>)

## <a id="q-e1966be5"></a>Question 1 · ID e1966be5

*Domain: Networking*

A technician is troubleshooting a SOHO network where all clients can communicate with each other using private IP addresses but cannot access external websites. The router has a valid public IP address on its WAN interface. Which of the following should the technician verify on the router?

- **A.** The wireless channel width is configured to the maximum bandwidth
- **B.** NAT is enabled on the router's WAN interface
- **C.** DHCP reservations are configured for each internal client
- **D.** The DHCP lease duration is set to at least 24 hours

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Wireless channel width affects throughput and signal quality for wireless clients but would not cause a situation where local communication works while all external website access fails. Reference: <https://www.comptia.org/certifications/a>
- **B.** If internal clients can communicate locally but cannot reach external websites despite the router having a valid public IP, NAT is likely disabled or misconfigured. NAT must translate private addresses to the public address for internet access. Reference: <https://datatracker.ietf.org/doc/html/rfc791>
- **C.** DHCP reservations ensure specific devices always receive the same IP address but are not required for internet connectivity. Dynamic DHCP assignments provide sufficient configuration for accessing external resources. Reference: <https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-scopes>
- **D.** DHCP lease duration controls how long a client retains its IP address configuration. Since clients already have valid private IP addresses and communicate locally, lease time is not the cause of the internet access failure.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%20e1966be5%5D%20A%20technician%20is%20troubleshooting%20a%20SOHO%20network%20where%20all%20cli&exam=220-1201&question=e1966be5>)

</details>

## <a id="q-5047ac89"></a>Question 2 · ID 5047ac89

*Domain: Mobile devices*

A technician is troubleshooting a tablet that fails to synchronize contacts and calendar data with the user's cloud account. The device has a stable Wi-Fi connection and can browse the internet normally. Which of the following should the technician verify next?

- **A.** The account credentials and sync settings on the device
- **B.** The NFC radio is currently enabled in the wireless settings
- **C.** The cellular data plan has sufficient remaining data bandwidth
- **D.** The Bluetooth pairing status with a nearby desktop computer

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When internet connectivity is confirmed, the next logical step for synchronization failures is to verify the user's cloud account credentials are correct and that sync is enabled for contacts and calendar in the device's account settings. Ref: CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 1.0 - Mobile Devices. Reference: <https://www.comptia.org/certifications/a>
- **B.** NFC is a very short-range communication technology used for contactless payments and quick device pairing. It has no role in cloud-based data synchronization of contacts and calendar events. Ref: CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 1.0 - Mobile Devices. Reference: <https://www.comptia.org/certifications/a>
- **C.** The scenario states the device is connected to Wi-Fi and can browse the internet without issues, so the cellular data plan is not relevant. The sync failure is isolated to the cloud account configuration. Ref: CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 1.0 - Mobile Devices. Reference: <https://www.comptia.org/certifications/a>
- **D.** Bluetooth provides direct short-range wireless connections for peripherals and file transfers. Cloud-based synchronization of contacts and calendar data uses the internet connection, not a Bluetooth link to a desktop. Ref: CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 1.0 - Mobile Devices. Reference: <https://www.comptia.org/certifications/a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%205047ac89%5D%20A%20technician%20is%20troubleshooting%20a%20tablet%20that%20fails%20to%20synch&exam=220-1201&question=5047ac89>)

</details>

## <a id="q-8a1abefb"></a>Question 3 · ID 8a1abefb

*Domain: Hardware*

A technician must deploy ruggedized PCs in a dusty industrial workshop where airborne particles are heavy, the processors are low-power, and minimizing internal dust buildup is a priority. Which of the following cooling approaches is the most appropriate?

- **A.** A custom open-loop liquid cooling system with exposed tubing
- **B.** Passive air cooling using a large heat sink with no fan
- **C.** A high-RPM fan-based air cooler pulling in workshop air
- **D.** Multiple intake fans with no dust filters installed

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A custom open-loop liquid system is complex, maintenance-heavy, and overkill for low-power processors, offering no advantage in a dusty, rugged setting. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>
- **B.** A large finned heat sink with no fan cools a low-power processor through passive convection while drawing no dusty air into the system, directly reducing internal particle buildup. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>
- **C.** A high-RPM fan continuously pulls dust-laden workshop air across the components, accelerating internal buildup and contradicting the goal of minimizing dust. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>
- **D.** Adding several unfiltered intake fans maximizes the volume of dusty air entering the chassis, which is the worst possible choice for this environment. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%208a1abefb%5D%20A%20technician%20must%20deploy%20ruggedized%20PCs%20in%20a%20dusty%20industria&exam=220-1201&question=8a1abefb>)

</details>

## <a id="q-8ff9eaa5"></a>Question 4 · ID 8ff9eaa5

*Domain: Virtualization and cloud computing*

A technician is explaining cloud service models to a project team. Which of the following best describes a managed runtime environment in PaaS?

- **A.** The provider delivers a complete ready-to-use application to end users over the internet
- **B.** The consumer manages the physical server hardware and configures the hypervisor environment
- **C.** The provider manages the OS, applies runtime updates, and maintains the platform
- **D.** The consumer installs and configures the operating system on provisioned virtual machines

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Delivering a complete ready-to-use application to end users describes Software as a Service (SaaS), not PaaS — PaaS provides a development platform rather than a finished application. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>
- **B.** Managing physical server hardware and hypervisors is the provider's responsibility in all cloud service models — consumers never manage physical infrastructure in cloud environments. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>
- **C.** In a PaaS managed runtime environment, the provider handles operating system patches, runtime updates, and platform maintenance so that developers focus solely on building and deploying applications. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>
- **D.** Installing and configuring the operating system on virtual machines is the consumer's responsibility in IaaS, not PaaS — PaaS abstracts the OS layer entirely from the consumer. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%208ff9eaa5%5D%20A%20technician%20is%20explaining%20cloud%20service%20models%20to%20a%20project&exam=220-1201&question=8ff9eaa5>)

</details>

## <a id="q-ad1fa5c2"></a>Question 5 · ID ad1fa5c2

*Domain: Hardware and network troubleshooting*

Which of the following is an advantage of using a physical loopback plug on an Ethernet port rather than pinging the loopback address 127.0.0.1?

- **A.** It measures cable signal attenuation rather than only verifying DHCP responses.
- **B.** It confirms DNS name resolution rather than only checking IP routing tables.
- **C.** It verifies the NIC hardware rather than only the TCP/IP software stack.
- **D.** It validates the switch port link status rather than only testing driver installation.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A loopback plug tests the NIC interface, not cable signal quality — measuring attenuation is a function of a cable certifier or cable tester device. Reference: <https://www.comptia.org/certifications/a>
- **B.** Neither a physical loopback plug nor pinging 127.0.0.1 tests DNS resolution — a loopback plug tests NIC hardware functionality, not name resolution services. Reference: <https://www.comptia.org/certifications/a>
- **C.** A physical loopback plug tests the NIC's actual transmit and receive circuitry at the hardware level, while pinging 127.0.0.1 only confirms the TCP/IP protocol stack is functioning within the operating system. Reference: <https://www.comptia.org/certifications/a> and <https://partners.comptia.org/docs/default-source/resources/comptia-a-220-1201-exam-objectives-(2-0).pdf>
- **D.** A loopback plug tests only the local NIC's send and receive capability and does not communicate with or confirm the status of any remote switch port. Reference: <https://www.comptia.org/certifications/a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%20ad1fa5c2%5D%20Which%20of%20the%20following%20is%20an%20advantage%20of%20using%20a%20physical%20l&exam=220-1201&question=ad1fa5c2>)

</details>

## <a id="q-39db6d5f"></a>Question 6 · ID 39db6d5f

*Domain: Hardware and network troubleshooting*

A technician is troubleshooting a desktop that powers on but produces no display. The motherboard has four diagnostic LEDs labeled CPU, DRAM, VGA, and BOOT. The VGA LED remains illuminated after startup. Which of the following should the technician do next?

- **A.** Reseat the graphics card and check its power cables.
- **B.** Install additional RAM modules into the empty DIMM slots.
- **C.** Replace the SATA cables connected to the storage drives.
- **D.** Reconnect the front panel header cables to the motherboard.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The VGA diagnostic LED on the motherboard is part of the POST system and indicates a problem with the graphics card or its connection. Reseating the GPU in its PCIe slot and verifying its power cable connections directly addresses the indicated failure point. Reference: <https://www.comptia.org/certifications/a>
- **B.** Adding more RAM does not address a VGA LED indicator. A memory-related POST failure would cause the DRAM diagnostic LED to illuminate, not the VGA LED. Reference: <https://www.comptia.org/certifications/a>
- **C.** SATA cables connect storage devices and have no relationship to the VGA diagnostic LED. A storage issue would cause the BOOT LED to illuminate rather than the VGA LED. Reference: <https://www.comptia.org/certifications/a>
- **D.** Front panel headers control power buttons, reset switches, and case LEDs. They have no impact on the VGA POST diagnostic and would not resolve a graphics card detection failure. Reference: <https://www.comptia.org/certifications/a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%2039db6d5f%5D%20A%20technician%20is%20troubleshooting%20a%20desktop%20that%20powers%20on%20but&exam=220-1201&question=39db6d5f>)

</details>

## <a id="q-474e3943"></a>Question 7 · ID 474e3943

*Domain: Hardware*

After upgrading a desktop CPU, a technician needs to verify that all processor cores are active and running at the proper speed. Which of the following locations allows the technician to enable or disable CPU cores?

- **A.** Windows Task Manager utility
- **B.** Windows Device Manager listing
- **C.** BIOS/UEFI firmware interface
- **D.** System Configuration boot options

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Task Manager displays real-time CPU utilization and core activity for monitoring purposes, but it does not provide the ability to enable or disable physical CPU cores at the hardware firmware level. Reference: <https://www.comptia.org/certifications/a>
- **B.** Device Manager lists logical processors and allows disabling of system devices at the operating system level, but it does not provide true hardware-level CPU core enabling as configured in BIOS/UEFI. Reference: <https://www.comptia.org/certifications/a>
- **C.** The BIOS/UEFI firmware provides hardware-level settings to enable or disable individual CPU cores, configure clock speed multipliers, and manage other low-level processor features before the operating system loads. Reference: <https://www.comptia.org/certifications/a>
- **D.** The System Configuration utility (msconfig) can limit the number of processors used during the Windows boot process, but it does not enable or disable physical CPU cores at the firmware level. Reference: <https://www.comptia.org/certifications/a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%20474e3943%5D%20After%20upgrading%20a%20desktop%20CPU%2C%20a%20technician%20needs%20to%20verify%20&exam=220-1201&question=474e3943>)

</details>

## <a id="q-43093690"></a>Question 8 · ID 43093690

*Domain: Hardware*

A user reports that the desktop computer fans are running at full speed and producing excessive noise even when the system is idle. Which of the following should the technician adjust to allow the fans to scale speed based on system temperature?

- **A.** The power supply voltage selector on the rear of the PSU
- **B.** The display adapter properties in Windows Device Manager
- **C.** The drive interface mode in the storage controller settings
- **D.** The fan curve in the BIOS/UEFI hardware monitor settings

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The PSU voltage selector switch sets the AC input voltage range for the power supply unit and has no relationship to controlling individual case fan speeds or thermal response behavior. Reference: <https://www.comptia.org/certifications/a> - CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 3.0 - Hardware.
- **B.** Windows Device Manager manages device drivers and hardware properties for display adapters but does not provide direct control over chassis fan speed curves or temperature-based fan behavior. Reference: <https://www.comptia.org/certifications/a> - CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 3.0 - Hardware.
- **C.** Storage controller settings manage drive interface modes such as AHCI or RAID configurations for connected storage devices and have no effect on chassis fan speed or thermal management. Reference: <https://www.comptia.org/certifications/a> - CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 3.0 - Hardware.
- **D.** The BIOS/UEFI fan curve settings define how fan speed responds to temperature thresholds, allowing fans to run quietly at low RPM during idle and automatically increase speed under heavy thermal load conditions. Reference: <https://www.comptia.org/certifications/a> - CompTIA A+ Core 1 (220-1201) Exam Objectives Domain 3.0 - Hardware.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%2043093690%5D%20A%20user%20reports%20that%20the%20desktop%20computer%20fans%20are%20running%20at&exam=220-1201&question=43093690>)

</details>

## <a id="q-645db30c"></a>Question 9 · ID 645db30c

*Domain: Networking*

A technician is configuring a firewall and needs to allow traffic so that workstations can resolve hostnames to IP addresses. Which of the following default ports should the technician open?

- **A.** 389
- **B.** 68
- **C.** 161
- **D.** 53

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Port 389 is assigned to LDAP (Lightweight Directory Access Protocol), which queries directory services for user and object information, not for hostname-to-IP resolution. Reference: <https://www.comptia.org/certifications/a> and <https://datatracker.ietf.org/doc/html/rfc4511>
- **B.** Port 68 is the DHCP client port used for receiving dynamically assigned IP address configurations from a DHCP server, not for resolving hostnames to IP addresses. Reference: <https://www.comptia.org/certifications/a> and <https://datatracker.ietf.org/doc/html/rfc2131>
- **C.** Port 161 is assigned to SNMP (Simple Network Management Protocol), which is used for monitoring and managing network devices, not for resolving hostnames. Reference: <https://www.comptia.org/certifications/a> and <https://datatracker.ietf.org/doc/html/rfc1157>
- **D.** Port 53 is assigned to DNS (Domain Name System), which is the protocol responsible for translating hostnames into IP addresses, making it the correct port to open for name resolution traffic. Reference: <https://www.comptia.org/certifications/a> and <https://datatracker.ietf.org/doc/html/rfc1035>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%20645db30c%5D%20A%20technician%20is%20configuring%20a%20firewall%20and%20needs%20to%20allow%20tr&exam=220-1201&question=645db30c>)

</details>

## <a id="q-17283aba"></a>Question 10 · ID 17283aba

*Domain: Hardware and network troubleshooting*

A technician runs a wire map test on a newly terminated Cat6 Ethernet cable. Which of the following does a wire map test verify?

- **A.** Electromagnetic interference protection from the cable shielding
- **B.** Pin-to-pin connectivity between both ends of the cable
- **C.** Maximum supported data transfer speed for the cable category
- **D.** Overall cable length and signal attenuation levels

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Shielding effectiveness testing requires specialized equipment that measures coupling attenuation, which is beyond the scope of a basic cable tester's wire map function. Reference: <https://www.comptia.org/certifications/a>
- **B.** A wire map test verifies that each pin at one end of the cable is connected to the correct corresponding pin at the other end, confirming proper termination and continuity through all conductors. Reference: <https://www.comptia.org/certifications/a>
- **C.** Data transfer speed validation requires a cable certifier that measures bandwidth and frequency performance, not a basic cable tester performing wire map verification. Reference: <https://www.comptia.org/certifications/a>
- **D.** Cable length measurement and attenuation testing require a time-domain reflectometer (TDR) or cable certifier, which are more advanced than a basic cable tester used for wire map tests. Reference: <https://www.comptia.org/certifications/a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1201%2017283aba%5D%20A%20technician%20runs%20a%20wire%20map%20test%20on%20a%20newly%20terminated%20Cat6&exam=220-1201&question=17283aba>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
