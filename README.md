# JANGOW-1.0.1-Walkthrough-Vulnhub

This is a walkthrough for the Jangow machine from VulnHub. It covers the entire exploitation process, including enumeration, LFI, credential discovery, privilege escalation, and finally rooting the machine.

# 1. Setup

* Import the .ova file into VirtualBox.
* Run the machine.
<img width="493" height="182" alt="VirtualBox_jangow 01_02_12_2026_06_47_3" src="https://github.com/user-attachments/assets/db10e834-659a-43ed-81b8-b9caf5074964" />

Target IP is 192.168.43.176

# 2. Port scanning with Nmap
    nmap -sV -sC 192.168.43.176
  <img width="800" height="329" alt="kali-linux-2026 1-vmware-amd64-2026-12-02-07-09-07" src="https://github.com/user-attachments/assets/3836d8a5-1fc1-470f-85f7-cf4b5dba1de3" />

Open Ports : 
  * 21 (FTP)
  * 80 (HTTP)

# 3. Web Enumeration
Visiting http://192.168.43.176 reveals a website with a "Buscar" tab.
<img width="1160" height="529" alt="kali-linux-2026 1-vmware-amd64-2026-12-02-07-25-19" src="https://github.com/user-attachments/assets/f801c4cc-e025-4cf7-9bef-a35b74a0132d" />
<img width="1160" height="381" alt="kali-linux-2026 1-vmware-amd64-2026-12-02-07-26-51" src="https://github.com/user-attachments/assets/29685436-066d-4694-9840-b242413530c8" />

On the blank page, there is nothing catchy.. however, when you look closely, something very interesting is in the URL that could facilitate what is called a Local File Inclusion(LFI) attack.

I tested a simple command injection payload (id) in this URL and it brought back positive results as shown below in photo.
<img width="1160" height="342" alt="kali-linux-2026 1-vmware-amd64-2026-12-02-07-43-06" src="https://github.com/user-attachments/assets/4e3e5e5c-fa41-46cb-8a67-00a3b5e37364" />




