
![GTFO Toolkit](https://github.com/user-attachments/assets/a23d7ea2-78d6-42e9-93b5-c534f84babc1)

# GTFO Toolkit

<div align="left">

  [![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](https://opensource.org/licenses/GPL-2.0)
  ![Language](https://img.shields.io/badge/Language-Shell%20Script-darkgreen)
  ![Category](https://img.shields.io/badge/Category-Privilege%20Escalation-brown)
  ![Platform](https://img.shields.io/badge/Platform-Linux-yellow)
  ![Security](https://img.shields.io/badge/Security-Offensive%20Security-red)
  ![CTF](https://img.shields.io/badge/CTF-Friendly-purple)

</div>

**Strongly inspired by GTFOBins. Built for lazy hackers (like me) who prefer to have everything in one place.**

GTFO Toolkit is a Linux privilege escalation toolkit designed to identify misconfigured binaries and assess potential privilege escalation vectors using techniques documented by GTFOBins.

The project brings together binary enumeration, permission analysis, and privilege escalation research in a single shell-based utility.

> GTFOBins is a community-driven collection of Unix binaries that can be abused to bypass local security restrictions when certain configurations or permissions are present. It serves as a valuable resource for security researchers, penetration testers, and system administrators.

## Binary Enumeration

GTFO Toolkit helps identify binaries associated with potentially insecure privilege configurations.

![Binary enumeration demonstration](https://github.com/user-attachments/assets/ec434264-d145-4f9a-a3f4-3c91b9f0f8ce)

## Supported Techniques

- **SUID:** Assessment of binaries with the set-user-ID permission bit enabled.

- **Sudo:** Assessment of binaries associated with elevated execution permissions through sudo.

- **Linux Capabilities:** Assessment of security implications associated with Linux capabilities, particularly `CAP_SETUID`.

- **Reverse Shell:** Includes techniques related to remote shell connectivity.

- **File Read:** Assessment of potential unauthorized access to privileged files.

- **Download:** Using misconfigured binaries to download remote files to the target machine.


The security impact of each technique depends on the binary, its permissions, and the target environment.

## Exploitation

### File Reading

<img width="800" height="602" alt="Gravaratela_20261215_151210-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/14a3d452-5ae3-4cff-bbcd-905816b382e6" />


### root Shell

<img width="930" height="630" alt="Gravaratela_20261215_152825-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/623fefda-b8f5-475a-8a61-ba592ac25152" />

##

![GTFO Toolkit overview](https://github.com/user-attachments/assets/45e90ab7-1c7d-42e7-b555-2d0099db3a0a)

## Inspiration & References

This project is strongly inspired by the work of the GTFOBins community.

- [GTFOBins Website](https://gtfobins.github.io/)
- [GTFOBins on GitHub](https://github.com/GTFOBins)

## Disclaimer

This project was built for fun, research, and cybersecurity education.

> Use it only in environments you own or have explicit authorization to assess. The author is not responsible for unauthorized use or damage caused by this software.
