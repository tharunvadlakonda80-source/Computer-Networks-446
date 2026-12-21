# EXPERIMENT 1
## Identification of Network Hardware and Network Troubleshooting

### Aim
To identify standard network hardware components such as NICs, switches, routers and cables, and to use network configuration and diagnostic commands to troubleshoot connectivity issues in a small office network.

### Objectives
1. Identify the functions of a Network Interface Card (NIC), switch, router and Ethernet cable.
2. View the IP configuration of a Windows computer.
3. Use basic network configuration and diagnostic commands.
4. Test connectivity and identify common network problems.

### Hardware and Software Requirements
- Computer with Windows 10/11
- Network Interface Card (NIC)
- Network Switch
- Router
- Ethernet Cable (Cat5e/Cat6)
- Command Prompt (CMD)

### Hardware Components and Their Functions

| Component | Purpose |
|---|---|
| NIC | Provides a computer with a wired or wireless network interface. |
| Network Switch | Connects multiple devices within the same LAN. |
| Router | Connects different networks and commonly provides Internet access. |
| Ethernet Cable | Carries data between computers, switches and routers. |
| Windows Computer | Used to inspect hardware and execute commands. |

### Procedure

**Step 1: Identify Network Hardware**

Identify the following components:
- Network Interface Card (NIC)
- Network Switch
- Router
- Ethernet Cable

**Step 2: Open Command Prompt**

1. Press `Windows + R`.
2. Type `cmd`.
3. Press Enter.

**Step 3: Execute Network Commands**

1. Display basic IP configuration:
   ```cmd
   ipconfig
   ```

2. Display detailed network configuration:
   ```cmd
   ipconfig /all
   ```

3. Test the local TCP/IP stack:
   ```cmd
   ping 127.0.0.1
   ```

4. Test default gateway connectivity:
   ```cmd
   ping 192.168.1.1
   ```
   Note: Use your actual default gateway address if it is different.

5. Test external IP connectivity:
   ```cmd
   ping 8.8.8.8
   ```

6. Test DNS name resolution:
   ```cmd
   nslookup google.com
   ```

7. Display the route to a destination:
   ```cmd
   tracert google.com
   ```

8. Display MAC addresses:
   ```cmd
   getmac
   ```

### Output Screenshots

The following screenshots are included as practical evidence:

1. Identification of Network Hardware Components
2. IP Configuration using ipconfig
3. Detailed IP Configuration using ipconfig /all
4. Local Connectivity using ping 127.0.0.1
5. Default Gateway Connectivity
6. External IP Connectivity using ping 8.8.8.8
7. DNS Resolution using nslookup google.com
8. Route Tracing using tracert google.com
9. MAC Address using getmac

### Result

The standard network hardware components were identified, and network configuration and diagnostic commands were executed to examine IP configuration, connectivity, DNS resolution, routing and MAC addresses.

### Conclusion

This experiment provides practical knowledge of basic network hardware components and Windows network troubleshooting commands.
