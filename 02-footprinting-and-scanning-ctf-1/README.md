# Assessment Methodologies: Footprinting and Scanning CTF 1

Reconnaissance is the initial phase of a penetration testing process where information about a target system is gathered to identify potential vulnerabilities. This phase involves actively or passively collecting data such as server headers, open ports, exposed directories, and system configurations. Techniques like scanning, querying DNS records, examining web application files (e.g., robots.txt), and analyzing response headers help uncover critical information that can aid in later exploitation phases. Effective reconnaissance allows testers to map the attack surface, prioritize targets, and plan their approach with minimal detection by the system's defenses.

This lab is designed to test your knowledge and skills in performing reconnaissance and identifying hidden information on a target web server.

## Lab Environment

Objective: Perform reconnaissance on the target and capture all the flags hidden within the environment.

Flags to Capture:
1. Flag 1: The server proudly announces its identity in every response. Look closely; you might find something unusual.
2. Flag 2: The gatekeeper's instructions often reveal what should remain unseen. Don't forget to read between the lines.
3. Flag 3: Anonymous access sometimes leads to forgotten treasures. Connect and explore the directory; you might stumble upon something valuable.
4. Flag 4: A well-named database can be quite revealing. Peek at the configurations to discover the hidden treasure.

## Tools

- Nmap
- FTP
- MySQL

## POC

![alt text](image-10.png)

## Solutions

### Flag 1: The server proudly announces its identity in every response. Look closely; you might find something unusual.

Curl the header to reveal the first flag:

![alt text](image.png)

### Flag 2: The gatekeeper's instructions often reveal what should remain unseen. Don't forget to read between the lines.

First see the `robots.txt` file:

![alt text](image-1.png)

curl the `/secret-info/`:

![alt text](image-2.png)

then curl the `/secret-info/flag.txt`:

![alt text](image-3.png)

### Flag 3: Anonymous access sometimes leads to forgotten treasures. Connect and explore the directory; you might stumble upon something valuable.

First, nmap the open ports and we see that FTP port is open with its specific version:

![alt text](image-4.png)

The problem "Anonymous access" indicates we do anonymous scan with Nmap Scripting Engine (NSE):

![alt text](image-5.png)

we see that anonymous access is allowed. Plus we see `flag.txt` file. we'll try curling the ftp server:

![alt text](image-6.png)

### Flag 4: A well-named database can be quite revealing. Peek at the configurations to discover the hidden treasure.

From the previous `ftp-anon` NSE enumeration, we can see that there's `creds.txt` file:

![alt text](image-7.png)

when we access it, we get a creds that probably belongs to mysql:

![alt text](image-8.png)

try login to mysql with the above creds:

![alt text](image-9.png)
