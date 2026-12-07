		# Linux Environment Setup
## Environment Details
	* OS: Ubuntu 22.04.5 LTS
	* Kernel: Linux 6.18.58.1
	* Platform: WSL2
	* Architecture: x86_64
## Commands Practiced
	### Kernel Information 
		Command: 
			uname -a
		Purpose:
			Displays Linux kernel and system information.
	
	### Operating System Information
		Command:
			cat /etc/os-release
		Purpose:
			Displays Linux distributin information.

	### Network Interfaces
		Command:
			ip addr
		Purpose:
			Displays network interfaces, IP addressesand interface status.
	### Routing Table
		Command:
			ip route
		Purpose:
			Displays routing information and default gateway.
	### Connectivity Test
		Command:
			ping -c 4 1.1.1.1
		Result:
			4 packets transmitted, 4 receives, o% packet loss.
	### DNS Resolution
		Command:
			getent hosts google.com
		Result:
			Successfully resolved google.com to an IPv6 address.
## Observation
	The Ubuntu WSL2 environment successfully established Ip connectivity and resolved domain name.
