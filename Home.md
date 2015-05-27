# What is EITT?

The EnCase Integrated Threat Toolkit (EITT) is a GUI interface for some EnCase Enterprise functions and Open Source Tools (OST) that are used during Incident Response Investigations. This tool was originally created to assist the less experienced Digital Forensic Incident Responders (DFIR) in learning how to use the OST tools through the continued use of the EITT. Below the reader will see a list of OST tools that are integrated with the EITT but it should be understood that this list of modules is not an all-inclusive list. Guidance Software (GSI) can add to this list of modules at the request of any client as long as the tool being integrated has a Command Line Interface (CLI) functionality with it. The EITT is an Enscript that is coded using the EnCase 7 enscripting language using the roles and permissions configured in the client’s SAFE. This allows the EITT to access a production network only after authenticating through the EnCase SAFE.

Note: This product will not work with any EnCase version prior to V7.

This tool can be setup and configured on most SEIM tools currently being used by a client. It is all dependent on the API functionality of the SEIM tool being used. It can also be setup as a manual launch from any desktop. There are a couple of ways to install this tool; first, it can be installed as a server instance meaning all the OST tools are placed on a server and the interface is launched from a user’s desktop. A service using port 8000 will establish communication between the server and the client. The second way is installing all the OST tools and the EITT interface on one machine. No matter which way is chosen the EITT can be integrated with the SEIM tool of chose.

Below is a current list of OST tools that have already been integrated into the EITT:

1. RAM Dump
2. Strings
3. Disk Capture
4. Malware Grab
5. MD5
6. RegRipper
7. PDF Parser
8. Volatility for Windows
9. Volatility for Linux
10. Volatility for MAC

# Who Created the EITT?

The persons involved in the creation of this tool are:

Mark Morgan, Principal Consultant, Guidance Software, West Coast Professional Services, Las Vegas, NV
Zach Gomez, Consultant (EnScript Guru), Guidance Software, West Coast Professional Services, Pasadena, CA
John Marsh, Principal Solutions Consultant, Guidance Software, San Francisco, CA.


