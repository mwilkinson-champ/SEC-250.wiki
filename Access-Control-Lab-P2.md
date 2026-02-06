Mark Wilkinson

Rob Neighbor 1 : 10.0.17.47

Aidan Neighbor 2: 10.0.17.46

Deliverable 1:

1. Inbound Connections are by default blocked on all networks.
1. Blocked
1. Most computers aren’t running services that require exposed ports.  This helps prevent remote exploitation of any services running on the computer.

Deliverable 2:

<img width="516" height="284" alt="Aspose Words 4ce31dff-7dea-4248-8869-297912ce81e7 002" src="https://github.com/user-attachments/assets/db5f414a-c5e0-4a25-8d85-3098f0ea5d43" />

Deliverable 3 & 4:

<img width="538" height="81" alt="Aspose Words 4ce31dff-7dea-4248-8869-297912ce81e7 001" src="https://github.com/user-attachments/assets/39519911-bd74-41bf-8875-86cdca85a695" />


Deliverable 5:

|Time|Source IP|Action|Result|Log|Notes|
| :- | :- | :- | :- | :- | :- |
|13:51:42|10\.0.17.47|GET /web1.html|Allow|IIS| Successful web request from user|
|13:51:44|10\.0.17.47|GET /web1.html|Allow|IIS|^|
|13:51:45|10\.0.17.47|GET /web1.html|Allow|IIS|^|
|13:52:01|10\.0.17.47|RDP Logon|Deny|RDP| Failed RDP attempt from user|
|13:52:04|10\.0.17.47|RDP Logon|Deny|RDP|^|
|13:52:06|10\.0.17.47|RDP Logon|Deny|RDP|^|
|13:52:07|10\.0.17.47|RDP Logon|Allow|RDP| Successful RDP login from user|
|13:52:43|localhost|GET /web1.html|Allow|IIS|Remote user RDP’ed in and accessed website locally|
|||||||
|||||||
|||||||
|||||||

Deliverable 6

What activity shows up in IIS logs but NOT in Event Viewer?

> IIS logs contain successful requests to the web server which do not appear in Event Viewer.

What activity shows up in Event Viewer but NOT in IIS logs?

> RDP attempts (and other login attempts).

Which neighbor's blocked web attempts appear in your logs? Why?

> Neither neighbor’s blocked web attempts appear.  This is because they were blocked by the firewall.  Unfortunately, firewall logging was configured with Windows default settings that don’t log dropped packets.

If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?

> 50 events with ID 4625 directly means 50 failed login attempts.  Within two minutes this is highly indicative of a brute force attack.

How many failed login attempts before you'd investigate?

> The answer to this question depends on many factors such as organization size, time over which login occurs, and where these logins were coming from.  In our limited scope environment I would begin investigating after 3 consecutive failed attempts.


