# Assessment Methodologies: Information Gathering CTF 1

This lab focuses on information gathering and reconnaissance techniques to analyze a target website. Participants will explore various aspects of the website to uncover potential vulnerabilities, sensitive files, and misconfigurations. By leveraging investigative skills, they will learn how to identify critical information that could assist in further penetration testing or exploitation.

## Lab Environment

1. This tells search engines what to and what not to avoid.
2. What website is running on the target, and what is its version?
3. Directory browsing might reveal where files are stored.
4. An overlooked backup file in the webroot can be problematic if it reveals sensitive configuration details.
5. Certain files may reveal something interesting when mirrored.

## Tools

- Firefox
- Curl
- HTTrack

> In this lab, the flag will follow the format: FLAG1{MD5Hash} OR FL@G1{MD5Hash}. For example, FLAG1{0f4d0db3668dd58cabb9eb409657eaa8}. You need to submit only the MD5 hash string, excluding the braces. For instance: 0f4d0db3668dd58cabb9eb409657eaa8.

## POC

![alt text](image-9.png)

## Solutions

### 1. This tells search engines what to and what not to avoid.

We could specify what the search engines should avoid in `robots.txt`:

![alt text](image.png)

### 2. What website is running on the target, and what is its version?

We could use a tool called `whatweb` to get to know the target website and its version

![alt text](image-1.png)

### 3. Directory browsing might reveal where files are stored.

Use dirbuster `dirb` to scan all the available routes in the website:

![alt text](image-4.png)

explore the path `/wp-content/uploads/`:

![alt text](image-5.png)

then go to `flag.txt`:

![alt text](image-6.png)

### 4. An overlooked backup file in the webroot can be problematic if it reveals sensitive configuration details.

Here, i use `dirb` again but to search for backup files (files with `.bak` extension):

![alt text](image-7.png)

Then curl the path with regex to find the flag:

![alt text](image-8.png)

### 5. Certain files may reveal something interesting when mirrored.

Mirror the website using httrack like the following:

![alt text](image-2.png)

then i notice some uncommon file called `xmlrpc0db0.php` then i show the file and found the flag:

![alt text](image-3.png)