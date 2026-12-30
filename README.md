# interview-questions

🔥 Round 1 — Linux L2 Troubleshooting
1. A RHEL 8 production server is completely unresponsive over SSH. Walk me through your troubleshooting process from the first alert until resolution.
2. SSH is failing, but ping is working. What could be the possible causes?
3. SSH is failing with “Connection refused.” What exactly does that tell you?
4. SSH is failing with “Connection timed out.” How is that different from connection refused?
5. SSH works using the IP address but not the hostname. How would you troubleshoot?
6. One user cannot SSH to the server, but other users can. What will you check?
7. Users suddenly cannot authenticate against LDAP/AD. How would you determine whether the problem is Linux, DNS, network, or authentication infrastructure?
8. A server has 100% CPU utilization. How do you identify the process responsible?
9. CPU usage is low, but the application says the server is slow. What would you investigate?
10. A server has 95% memory utilization. How do you determine whether this is actually a problem?
11. What is the difference between free memory, available memory, cache and swap?
12. Swap utilization is continuously increasing. What would you investigate?
13. A filesystem suddenly reaches 100%. What is your troubleshooting procedure?
14. df -h shows /var at 100%, but du -sh /var/* doesn't account for the entire usage. Why?
15. A filesystem has enough free space according to df -h, but an application says there is no space left. What could cause this?
16. What happens when /boot becomes 100% full?
17. How would you safely clean old kernels from a RHEL server?
18. A server fails to boot after kernel patching. Explain your troubleshooting process.
19. How would you boot an older kernel after a failed kernel upgrade?
20. What is the difference between systemd, systemctl and journald?
🔥 Round 2 — Services, Processes & Logs
21. A service is showing failed in systemctl status. What commands would you run next?
22. Explain the difference between:
systemctl start
systemctl enable
systemctl restart
systemctl reload

23. A service starts successfully but stops again after five minutes. How would you investigate?
24. How do you find which process is listening on TCP port 8080?
25. What is the difference between ps, top, htop and ss?
26. How do you identify which process is consuming the most CPU?
27. How do you identify which process is consuming the most memory?
28. How would you investigate a process that is in D state?
29. What is a zombie process? How do you troubleshoot it?
30. How would you find logs for a service managed by systemd?
31. What is the difference between:
journalctl -b
journalctl -xb
journalctl -u <service>

32. A server rebooted unexpectedly. How would you determine why?
33. How would you find out when a server was last rebooted?
34. How do you determine whether a server reboot was initiated by a user, automation, or system failure?
🔥 Round 3 — LVM & Filesystems
35. Explain the complete relationship between:
Disk → Partition → PV → VG → LV → Filesystem → Mount point
36. You are asked to increase /opt from 50 GB to 100 GB. Walk me through the exact process.
37. What is the difference between lvextend and resize2fs?
38. Why do we use xfs_growfs with XFS?
39. Can you reduce an XFS filesystem?
40. Can you reduce an ext4 filesystem?
41. A new 100 GB disk has been attached to a VMware VM. How do you identify it inside RHEL?
42. After adding a disk from VMware, Linux doesn't detect it. What would you check?
43. Explain:
pvcreate
vgcreate
lvcreate
lvextend

44. What happens if you extend the LV but don't extend the filesystem?
45. How do you verify whether a filesystem is XFS or ext4?
46. What is the difference between df -h and du -sh?
47. A mount point is missing after reboot. How do you troubleshoot it?
48. What would you check in /etc/fstab before rebooting a production server?
🔥 Round 4 — Patching — VERY IMPORTANT FOR YOU
This JD specifically mentions manual patching, Satellite, Automox, pre-checks, post-checks and rollback readiness. Expect several questions here.
49. Explain your complete monthly Linux patching process.
50. What pre-checks do you perform before patching a production server?
51. Why do you check /boot before kernel patching?
52. Why do you check disk space before patching?
53. How do you check whether a server has pending updates?
54. Explain the difference between:
yum
dnf
rpm

55. What is the difference between installing a package using rpm and yum/dnf?
56. rpm -ivh package.rpm fails because of dependencies. What would you do?
57. What is Red Hat Satellite and why is it used in enterprise environments?
58. Explain the relationship between Satellite → Content View → Lifecycle Environment → Repository.
59. How would you verify that a server is receiving packages from Satellite?
60. What would you check if yum update suddenly cannot find any packages?
61. A production server was patched successfully but the application doesn't start after reboot. What is your approach?
62. What is your rollback strategy after a failed kernel patch?
63. Is reboot always required after patching Linux?
64. How do you determine whether a reboot is required after patching?
65. What are your post-patching checks?
66. Application owner says, “Don't reboot the server; just install the patches.” What do you do?
67. During patching, yum update fails halfway through. What would you do?
68. How do you verify whether all packages were successfully updated?
69. What is the difference between security patching, bug-fix updates, kernel updates and OS upgrades?
70. What is the difference between patching and upgrading?
🔥 Round 5 — Scenario: Production Patch
Interviewer:
“You have a critical RHEL 8 production server. The maintenance window is only two hours. The application team has approved patching. Explain exactly what you will do.”

I would expect you to cover:

Before patching
- Confirm change ticket
- Confirm maintenance window
- Application owner confirmation
- Check server health
- CPU/memory
- Filesystem
- /boot
- Current kernel
- Mount points
- Application/service status
- Backup/snapshot status where applicable
- Repository/Satellite connectivity
- Patch list
During patching
- Apply approved patches
- Monitor output/errors
- Validate package transaction
- Reboot if required
After reboot
- SSH/login
- hostname
- uptime
- kernel
- filesystem/mounts
- services
- application validation
- monitoring
- security/agent status
- application-owner confirmation
- ServiceNow update
That answer will sound much more L2 than simply saying “I run yum update and reboot.”
🔥 Round 6 — SUDO, Users & SSH
71. How do you create a user in RHEL?
72. How do you create a user with a specific UID and primary group?
73. How do you lock and unlock a user?
74. How do you check whether a user account is expired?
75. How do you troubleshoot a user who suddenly cannot log in?
76. What is the difference between /etc/passwd, /etc/shadow and /etc/group?
77. How does SUDO work?
78. Where is the sudo configuration stored?
79. Why should you use visudo instead of directly editing /etc/sudoers?
80. A user says:
“I have sudo access but I still cannot execute the command.”

What would you check?
81. How do you give a user permission to execute only:
systemctl restart httpd

using sudo?
82. What is the difference between:
su
su -
sudo -i

83. Explain SSH key-based authentication.
84. Where should the public key be stored on the destination server?
85. What permissions should ~/.ssh and authorized_keys normally have?
86. SSH key authentication suddenly stopped working. What would you check?
🔥 Round 7 — DNS & Networking
87. A server can ping 8.8.8.8 but cannot resolve google.com. What's wrong?
88. A server can resolve DNS but cannot connect to an application port. How do you troubleshoot?
89. Explain the difference between:
ping
telnet
nc
curl
ss

90. Which command would you use to check listening TCP and UDP ports?
91. What does ss stand for?
92. How do you check the server's DNS configuration?
93. What files are important for DNS configuration in RHEL?
94. How do you troubleshoot intermittent network connectivity?
95. What is the difference between TCP and UDP?
96. Explain the TCP three-way handshake.
97. A server can communicate with some servers but not others. What would you investigate?
🔥 Round 8 — Enterprise Agents
This is a big JD-specific area.
98. SentinelOne agent is installed but showing offline. How would you troubleshoot?
99. Tenable agent is not reporting to the console. What would you check?
100. Splunk Universal Forwarder is installed but logs aren't reaching Splunk. Walk me through troubleshooting.
101. VMware Tools is showing an outdated version. How would you handle it?
102. Monitoring says the server is down, but SSH works. What would you investigate?
103. Monitoring agent is consuming 100% CPU. What would you do?
104. How would you verify whether an agent/service is running?
105. How would you determine which configuration file a Linux agent is using?
106. An agent installation fails because of package dependencies. How would you troubleshoot?
🔥 Round 9 — VMware
107. What is a VMware snapshot?
108. Why shouldn't production snapshots be kept for a long time?
109. A VMware VM is running extremely slowly. What Linux-side checks would you perform?
110. A disk was expanded from VMware from 100 GB → 200 GB, but Linux still shows 100 GB. What do you do?
111. How do you rescan a SCSI device in Linux?
112. How do you identify disks attached to a Linux VM?
113. What information can you collect from a VMware/Linux environment when escalating a VM performance issue?
🔥 Round 10 — Ansible & Shell
114. What is Ansible and why would you use it for Linux administration?
115. Explain:
Control Node → Inventory → Playbook → Module → Managed Node
116. What is an Ansible inventory?
117. What is an Ansible ad-hoc command?
118. How would you check disk space on 1,000 servers using Ansible?
119. How would you safely automate patching across hundreds of servers?
120. Why shouldn't you patch all production servers simultaneously?
121. How would you implement batches/rolling patching?
122. What is Ansible serial?
123. How would you handle a server where patching fails halfway through an Ansible playbook?
124. What is an Ansible handler?
125. What is idempotency?
126. Write a shell script that alerts when /var exceeds 80%.
127. Write a shell script to check whether a service is running.
128. How would you write a script to check CPU, memory and filesystem utilization?
🔥 Round 11 — P1/P2 Incident Management
These can separate an actual L2 engineer from someone who memorized commands.
129.
“A critical production application is down. 500 users are impacted. The application team says the Linux server is the problem.”

What do you do?
130.
“The server is reachable, but the application port is not responding.”

Walk me through it.
131.
“The server suddenly rebooted during business hours.”

What evidence do you collect?
132.
“The filesystem reached 100% and the application crashed.”

What do you do first?
133.
“CPU is 100% and the business is demanding immediate resolution.”

How do you troubleshoot without blindly killing processes?
134.
“The server is completely frozen.”

How do you distinguish between an OS problem, VM problem, storage problem and network problem?
135.
“You don't know the root cause but the incident is P1.”

How do you communicate with stakeholders?
🔥 Round 12 — ServiceNow / ITSM
136. Explain the difference between Incident, Change, Request and Problem.
137. When do you create a Change instead of an Incident?
138. What information should be included in a Change ticket for Linux patching?
139. What is an RCA?
140. What should a good Linux RCA contain?
141. How do you maintain SLA during a P1 incident?
142. Why is documentation important in L2 infrastructure support?
143. What information should you provide when escalating an issue to L3?
💀 Round 13 — Interviewer Trap Questions
These are the ones I'd especially practice because interviewers use them to expose bluffing.
144.
“You have 4+ years Linux experience. Tell me something you've troubleshot that you could not solve immediately.”

Don't say:
“I haven't faced such an issue.”

Tell a genuine difficult incident and explain how you investigated it.
145.
“What happens internally when you execute systemctl restart httpd?”
146.
“What happens when you type ssh user@server?”

They may expect:

DNS → TCP connection → port 22 → SSH handshake → authentication → authorization → shell/session.
147.
“What happens when Linux boots?”

BIOS/UEFI → bootloader → kernel → initramfs → systemd → targets/services.
148.
“Your df -h shows 100%, but du doesn't. Explain technically.”

Think:

deleted-but-open files.

Then mention:
lsof +L1

149.
“Why is load average high when CPU utilization is only 20%?”

Think:
- I/O wait
- blocked processes
- disk/storage latency
- D-state processes
150.
“Why does ping work but SSH fail?”

Don't answer only “firewall.”

Think:
- sshd
- port 22
- firewall
- ACL/security group
- TCP connectivity
- SSH configuration
- authentication
- resource exhaustion
- TCP wrappers on older systems
🧨 Final Boss Scenario
I would absolutely practice this before Wednesday.
“You are the L2 Linux engineer on a P1 bridge. A RHEL 8 production VM suddenly becomes extremely slow. Users are reporting application timeouts. Monitoring shows CPU at 25%, memory at 70%, filesystem at 85%. SSH works but commands take 30–60 seconds to execute. The application team says nothing changed. What do you do?”

A strong answer should lead you toward:

1. Establish impact
→ How many users/services? What changed? When did it start?

2. Check OS responsiveness
uptime
top
free -m
vmstat 1 5
iostat

3. Check processes
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head

4. Check I/O
→ High wa?
→ D-state processes?
→ Storage latency?

5. Check filesystem
df -h
df -i

6. Check logs
journalctl -p err
dmesg

7. Check network/application connectivity

8. Correlate with VMware
→ datastore latency
→ CPU ready
→ memory ballooning/swapping
→ underlying host/storage issue

9. Engage appropriate team
→ VMware / Storage / Network / Application depending on evidence.

10. Keep the P1 bridge updated with facts, not guesses.

That last part matters enormously for this role.
🎯 What I think your interviewer will focus on
Based on this JD, I'd weight your preparation roughly like this:
Area	Priority
RHEL troubleshooting	🔴🔴🔴🔴🔴
Production scenarios	🔴🔴🔴🔴🔴
Patching + Satellite	🔴🔴🔴🔴🔴
Filesystem + LVM	🔴🔴🔴🔴
SSH + DNS + networking	🔴🔴🔴🔴
Services + logs	🔴🔴🔴🔴
Incident/P1 handling	🔴🔴🔴🔴
Users/SUDO	🔴🔴🔴
Ansible	🔴🔴🔴
VMware	🔴🔴🔴
Enterprise agents	🔴🔴🔴
ServiceNow	🔴🔴
Jenkins/Python	🔴
And one important point from your previous interview preparation: don't give the interviewer a list of Linux commands as your answer. For L2 roles, keep using the pattern:

Identify → Gather evidence → Isolate → Fix → Validate → Communicate → Document.

That structure makes you sound like an engineer rather than someone reciting df -h from muscle memory.

If you want to train properly before the 26th, the best next step is a hard mock interview where I act as the interviewer and ask these one at a time, including follow-up questions and deliberately challenging weak answers.



----------------------------------------------------------------------




structure Analyst JD. The key difference is the emphasis on Linux internals, systemd, kernel troubleshooting, performance tuning, SELinux, networking, LVM/storage, and Ansible/Terraform.

I’ll use these exact JD areas as the foundation:
RHEL/CentOS/Ubuntu → SUSE → Installation → Linux internals → Users/groups/packages → Filesystems → Kernel → Patching → Performance → LVM → Advanced systemd → Networking → SELinux → Ansible/Terraform → Storage/Network/Backup integration → 24×7 mission-critical support.

🔥 Tata Electronics — 120+ Hard Scenario Questions
A. Linux Installation & Administration — 15
1. You need to install RHEL on a bare-metal server. Walk me through the complete installation process.
2. A RHEL server installation completes, but the server does not boot. What would you check?
3. How would you troubleshoot a server stuck at the GRUB prompt?
4. A server boots into emergency mode after modifying /etc/fstab. How do you recover it?
5. How would you configure hostname, IP address, DNS and default gateway after installation?
6. NetworkManager is running, but the configured IP address disappears after reboot. What would you check?
7. How do you identify which network interface is associated with a particular IP?
8. How would you configure a static IP on RHEL 8/9?
9. How would you safely decommission a Linux server?
10. Before decommissioning a production server, what validations would you perform?
11. A newly installed server cannot connect to the corporate network. How would you troubleshoot?
12. A Linux server has multiple network interfaces. How would you determine which interface is handling application traffic?
13. How would you compare configuration differences between two Linux servers?
14. How would you identify the OS version, kernel version and architecture?
15. How would you troubleshoot a server whose hostname resolves differently from the configured hostname?
B. Linux Architecture & Internals — 15
16. Explain the Linux boot process from power-on until the login prompt.
17. What happens internally when you execute:
ls -l

18. What happens when you execute:
systemctl restart sshd

19. What happens when you execute:
ssh user@server

20. Explain the relationship between kernel, system calls, processes and hardware.
21. What is the difference between user space and kernel space?
22. What is a system call? Give examples.
23. What happens when a process requests memory from the kernel?
24. Explain virtual memory in Linux.
25. What is the difference between physical memory, virtual memory, cache and swap?
26. What is a context switch?
27. What is load average and how is it calculated?
28. Why can load average be high even when CPU utilization is low?
29. What are interrupts and soft interrupts?
30. What is the difference between a process and a thread?
C. Processes & Performance — 20
31. Production server CPU suddenly reaches 100%. What is your troubleshooting sequence?
32. CPU is 95%, but the application team says their application is normal. What do you check?
33. CPU utilization is only 20%, but users report severe slowness. What do you investigate?
34. Load average is 30, but CPU utilization is only 25%. Explain possible causes.
35. How do you identify the process consuming the highest CPU?
36. How do you identify the process consuming the highest memory?
37. A process is consuming memory continuously and never releasing it. What would you investigate?
38. A server starts using swap heavily. How would you troubleshoot?
39. Memory utilization is 95%, but the server is not swapping. Is this necessarily a problem?
40. Explain the output of:
free -m

41. How would you use vmstat for performance troubleshooting?
42. How would you use sar to investigate yesterday's CPU utilization?
43. How would you investigate historical memory utilization?
44. What would you check if I/O wait is very high?
45. A process is stuck in D state. What does that mean?
46. Can you kill a process in D state? What would you investigate instead?
47. What is a zombie process?
48. How do you find the parent process of a zombie?
49. A server becomes slow every day at 2 AM. How would you identify the reason?
50. How would you distinguish between CPU, memory, network and storage-related performance problems?
D. Filesystem & Storage — 20
51. /var suddenly becomes 100% full. What is your sequence of troubleshooting?
52. df -h shows 100%, but du -sh doesn't show corresponding usage. Why?
53. How do you find deleted files that are still consuming disk space?
54. What happens when a filesystem reaches 100%?
55. What happens when inode utilization reaches 100% while disk space is still available?
56. How do you check inode utilization?
57. A filesystem unexpectedly becomes read-only. What would you investigate?
58. /etc/fstab contains an incorrect entry and the server won't boot. How do you recover?
59. A filesystem is mounted manually but disappears after reboot. Why?
60. How do you identify which filesystem contains a particular directory?
61. Explain:
Disk → Partition → PV → VG → LV → Filesystem → Mount point
62. A new disk is added to a server but Linux doesn't detect it. What do you do?
63. How do you rescan SCSI devices?
64. A 100 GB disk is expanded to 200 GB from the storage/VMware side. Linux still shows 100 GB. What do you do?
65. How do you extend an XFS filesystem?
66. How do you extend an EXT4 filesystem?
67. Can XFS be reduced?
68. You extended an LV but the filesystem still shows the old size. Explain why.
69. VG has 100 GB free but the LV cannot be extended. What could be wrong?
70. How would you troubleshoot high storage latency?
E. LVM — 15
71. Explain pvcreate, vgcreate, lvcreate and lvextend.
72. How would you create a new 50 GB LVM filesystem?
73. How do you extend an LV online?
74. What is the difference between extending an LV and extending a filesystem?
75. How do you determine whether an LV is XFS or EXT4?
76. How do you identify free space in a VG?
77. What happens if a PV fails?
78. How would you troubleshoot an LVM volume that is not visible?
79. What is an LVM snapshot?
80. What are the risks of keeping LVM snapshots for a long time?
81. How would you migrate data from one PV to another?
82. What is pvmove?
83. How would you remove a PV from a VG safely?
84. How would you troubleshoot LVM metadata corruption?
85. A production filesystem needs expansion with zero downtime. Explain your approach.
F. Kernel Upgrades & Troubleshooting — 15
86. Explain the Linux kernel boot process.
87. How do you check the running kernel version?
88. How do you check installed kernels?
89. A new kernel was installed but the server still boots with the old kernel. Why?
90. A server fails to boot after a kernel upgrade. What is your recovery procedure?
91. How would you boot into an older kernel?
92. What is initramfs?
93. What happens if the initramfs image is missing?
94. How would you rebuild initramfs?
95. What is GRUB?
96. What is the difference between GRUB and the Linux kernel?
97. How would you troubleshoot a kernel panic?
98. A server repeatedly kernel-panics after reboot. What evidence would you collect?
99. How would you investigate hardware-related kernel errors?
100. How would you determine whether a performance issue started after a kernel upgrade?
🔥 G. Systemd — 15
101. Explain systemd architecture.
102. What is a systemd unit?
103. What is the difference between a service, target, socket and timer unit?
104. Explain:
systemctl start
systemctl stop
systemctl restart
systemctl reload
systemctl enable
systemctl disable

105. What is the difference between enable and start?
106. A service starts manually but doesn't start during boot. What do you check?
107. A service is continuously restarting. How do you troubleshoot it?
108. How do you find why a systemd service failed?
109. How do you check service dependencies?
110. What is systemctl list-dependencies?
111. What is a systemd target?
112. What is the difference between multi-user.target and graphical.target?
113. How would you create a custom systemd service?
114. How would you configure a service to automatically restart after failure?
115. A service takes five minutes to start during boot. How would you identify the bottleneck?
🔥 H. Networking — 15
116. Server can ping its gateway but cannot reach an external server. What do you check?
117. Server can ping 8.8.8.8 but cannot resolve google.com. Troubleshoot.
118. DNS resolution works, but the application port is unreachable. What do you check?
119. SSH gives Connection refused. Explain.
120. SSH gives Connection timed out. Explain.
121. How do you identify whether port 443 is listening?
122. How do you identify which process owns a particular port?
123. How do you troubleshoot intermittent packet loss?
124. What is the difference between TCP and UDP?
125. Explain TCP three-way handshake.
126. How would you troubleshoot a routing problem?
127. How do you check the routing table?
128. How would you troubleshoot a firewall issue using firewalld?
129. How do you check whether SELinux is blocking network access?
130. Application works locally but not remotely. What could be wrong?
🔐 I. SELinux — 15
131. What is SELinux?
132. Explain Enforcing, Permissive and Disabled modes.
133. How do you check SELinux status?
134. Application works when SELinux is disabled but fails when enforcing. What do you do?
135. Would you immediately disable SELinux in production?
136. What is an SELinux context?
137. Explain:
ls -Z

138. What are SELinux booleans?
139. How do you troubleshoot an SELinux denial?
140. Where would you look for SELinux denial logs?
141. What is audit2why?
142. What is audit2allow?
143. Why can blindly using audit2allow be dangerous?
144. A web server needs to access files from a non-standard directory. How would you configure SELinux correctly?
145. A service cannot bind to a non-standard port because of SELinux. How would you troubleshoot and fix it?
🤖 J. Ansible / Terraform — 10
146. Explain Ansible architecture.
147. What is an Ansible inventory?
148. What is an Ansible playbook?
149. What is idempotency?
150. How would you check disk utilization on 1,000 servers using Ansible?
151. How would you safely patch 500 production servers using Ansible?
152. An Ansible playbook succeeds on 95 servers but fails on 5. How would you troubleshoot?
153. How would you implement rolling/controlled patching?
154. What is Ansible serial?
155. How is Terraform different from Ansible?
💾 K. Storage / Backup Integration — 10
156. Application reports slow disk performance. How would you determine whether the issue is Linux or SAN/storage?
157. A SAN LUN is presented to Linux but isn't visible. What would you check?
158. How would you identify multipath devices?
159. A backup job suddenly starts failing for one Linux server. What would you investigate?
160. Backup team says the server is not reachable, but SSH works. What do you check?
161. How would you validate that a filesystem is properly backed up?
162. How would you troubleshoot NFS connectivity?
163. NFS mount hangs when accessed. What could cause it?
164. Storage team asks you for diagnostics. What information would you provide?
165. How would you coordinate Linux, Storage and Backup teams during a production incident?
🚨 L. Mission-Critical / P1 Scenarios — 15
166. A production RHEL server suddenly becomes extremely slow. Walk me through your complete troubleshooting.
167. A critical application is down, but the Linux server is reachable. What do you check?
168. The server is unreachable during a production outage. How do you determine whether it's Linux, VMware, Network or Storage?
169. Five production servers become unavailable simultaneously. What is your approach?
170. A server unexpectedly reboots during business hours. How do you determine the root cause?
171. CPU reaches 100% during a P1 incident. The application team demands immediate action. What do you do?
172. / reaches 100% during a P1 incident. What is your immediate action?
173. SSH stops working on a production server, but the application is still running. How do you investigate?
174. The application team says “nothing changed,” but the issue started immediately after maintenance. How do you investigate?
175. A server fails immediately after patching. How do you handle the incident?
176. L1 escalates an incident to you with only “server is down.” What information do you request?
177. You cannot determine the root cause during the P1 bridge. How do you communicate?
178. When would you involve L3 Engineering?
179. When would you involve the Storage/Network team?
180. What information should be included when escalating a Linux incident to another technical team?
