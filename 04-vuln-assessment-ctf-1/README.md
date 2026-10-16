# Assessment Methodologies: Vulnerability Assessment CTF 1

Vulnerability Assessment is the process of systematically identifying, analyzing, and prioritizing security weaknesses in a system or network. It involves the use of tools like Nmap to discover open ports and services, as well as platforms like Nessus to detect misconfigurations, outdated software, and potential vulnerabilities. This assessment helps in understanding the security posture of the target environment, providing insights into exploitable weaknesses that attackers might leverage. By conducting a thorough vulnerability assessment, you can not only uncover hidden threats but also develop strategies to mitigate them effectively.

This lab is designed to test your knowledge and skills in vulnerability assessment and identifying hidden information on a target web server.

## Lab Environment

In this lab environment, you will have access to a target machine available at http://target.ine.local. Additionally, a Nessus dashboard is set up for vulnerability scanning and can be accessed via https://localhost:8834/. Use the provided credentials to log into the Nessus dashboard for further analysis.

Credentials:

```
Username: admin
Password: adminpasswd
```

Objective: Identify the services running on the machine, perform a detailed vulnerability scan, and capture all the flags hidden within the environment.

Flags to Capture:

- Flag 1: Explore hidden directories for version control artifacts that might reveal valuable information.
- Flag 2: The data storage has some loose security measures. Can you find the flag hidden within it?
- Flag 3: A PHP file that displays server information might be worth examining. What could be hidden in plain sight?
- Flag 4: Sensitive directories might hold critical information. Search through carefully for hidden gems.

## Tools

The best tools for this lab are:
- Nmap
- Nessus

## POC

## Solutions

### Flag 1: Explore hidden directories for version control artifacts that might reveal valuable information.

to explore hidden directories, we could utilize a directory listing tool called `gobuster` following is the result: [gobuster-report.txt](/04-vuln-assessment-ctf-1/gobuster-report.txt)

in there we could see `/.git` which is "version control" artifact, we try to see whats in there:

![alt text](image-1.png)

there's `flag.txt`:

```sh
root@INE:~/Desktop# curl http://target.ine.local/.git/flag.txt
FLAG1_b7a39eca020f48ba819a048266e59c1a
```

### Flag 2: The data storage has some loose security measures. Can you find the flag hidden within it?

From out previous dir scanning with gobuster [gobuster-report.txt](/04-vuln-assessment-ctf-1/gobuster-report.txt) we could see a common database access path `phpmyadmin`:

```
/phpmyadmin           (Status: 301) [Size: 324] [--> http://target.ine.local/phpmyadmin/]
```

and when we access it we could access the db without needing to login:

![alt text](image-3.png)

the flag could be found buried within mysql database, secret_info table content:

![alt text](image-4.png)

### Flag 3: A PHP file that displays server information might be worth examining. What could be hidden in plain sight?

we could see a file called `phpinfo.php` from our previous scan in [gobuster-report.txt](/04-vuln-assessment-ctf-1/gobuster-report.txt)

here's the interesting content:

![alt text](image-2.png)

### Flag 4: Sensitive directories might hold critical information. Search through carefully for hidden gems.

from the above nessus scan result in `Web Server robots.txt information disclosure`

we could see the content of robots.txt as the following:

![alt text](image.png)

the interesting "sensitive directory" seems like `passwords` and it contains flag.txt as the following:

```sh
root@INE:~/Desktop# curl http://target.ine.local/passwords/flag.txt
FLAG4_3ce24ee99aea4f408a73c1e6399e7118
```