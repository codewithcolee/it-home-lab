# IT Home Lab Portfolio

I use a Windows virtual machine to practice troubleshooting
and document how I work through common IT support tasks.

## Lab 001 | Windows Network Diagnostics

**Goal:** Check the network configuration of my Windows VM.

**What I did:** Ran `ipconfig /all` and reviewed the active
network adapter, IP address, default gateway, and DNS settings.

**What I verified:** Successfully executed ipconfig /all and verified that all intended local network settings were correct.
DNS functionality and communication between virtual machines will be verified in future labs.

**What I learned:** [I learned how to use ipconfig /all to review a Windows computer’s IP address, default gateway, and DNS settings. If a user says they can’t get online, I can use that information to decide what to check next. For example, if the IP address starts with 169.254, I’d check whether the computer received an address from DHCP. If connections by IP address work but websites don’t load by name, I’d check DNS.]
