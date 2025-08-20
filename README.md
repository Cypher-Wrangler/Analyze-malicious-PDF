# Analyze-malicious-PDF
Used Remnux to identify and analyze a malicious PDF document without opening it.

# Used exftool to get metadata about the file
<img width="827" height="441" alt="Screenshot 2025-08-20 125919" src="https://github.com/user-attachments/assets/f7b3929d-fda0-40d1-98ec-16c304842406" />

- Generate a file has on this PDF file using sha256sum
<img width="739" height="42" alt="Screenshot 2025-08-20 130035" src="https://github.com/user-attachments/assets/40087d19-67c4-42b1-abd6-cecb8ede46d5" />

- Did OSINT to get additional context of the file using it hash in VIrusTotal
  At the time of analysis 29 security vendors flagged this file as malicious. It was categorised as a trojan and downloader with a family label of powershell,
  yxebdz & stealc
  <img width="2392" height="1140" alt="Screenshot 2025-08-20 131217" src="https://github.com/user-attachments/assets/ae737116-ddef-49d2-be48-93a459713b45" />
# used peepdf to interact with the file
<img width="875" height="684" alt="Screenshot 2025-08-20 132244" src="https://github.com/user-attachments/assets/fa77e21c-58b4-43ad-ae8f-9764e382fdcf" />

- From the interaction the catalog is in object 1, info in object 20 and javascript in object 8 as well as 4 suspicious elements:
  <img width="876" height="335" alt="Screenshot 2025-08-20 132800" src="https://github.com/user-attachments/assets/111ce9ee-44ac-4e63-84f1-8fafdb13358f" />
-Delving into object 1 (catalog) it has the following elements: <img width="867" height="141" alt="Screenshot 2025-08-20 133324" src="https://github.com/user-attachments/assets/dcfa3216-d648-42bc-83ff-9327952bafc0" />

- Analysing object 3 (Acroform), attackers use Acroforms for exploits, phishing, payload delivery, and obfuscation because they look like normal interactive PDFs but can hide malicious automation
  <img width="857" height="88" alt="Screenshot 2025-08-20 134539" src="https://github.com/user-attachments/assets/af479c19-6c20-4b00-b834-ad6abff4c63b" />

- There is an XFA keyword referencing various objets; drill into each object;
- Object 7 has very interesting info:
  <img width="902" height="359" alt="Screenshot 2025-08-20 134729" src="https://github.com/user-attachments/assets/d1b2598d-68e4-47df-abbf-30362f8c595a" />
We can see some jscript. There is a variable for 'c' which will run powershell and request a URL named https://brazilanimalshelp.com to download a file called stale.exe.
Once downloaded it would output it to the directory of APPDATA\\Microsoft\\Windows\\Start Menu\\Programs\\Startup and create a file called SecurityUpdate.exe and execute it using WSCRIPT.Shell.
This a persistence tactic whwre attackers put malicious files in this specific directory so that the executable would run automatically when a user restarts their machine and likely connect back to the attacker to establish a C2 connection.

- Perform OSINT on brazilanimalshelp.com domain.
    VirusTotal : 16 vendors flagged this a malicious and the comment mentions that it relates to a Stealc payload delivery server:
   <img width="1020" height="1261" alt="Screenshot 2025-08-20 140721" src="https://github.com/user-attachments/assets/37a50d2a-913a-47f9-a704-b3f2b9eaeb24" />
-Info on Stealc: <img width="1013" height="393" alt="Screenshot 2025-08-20 141300" src="https://github.com/user-attachments/assets/10b27048-10fc-495a-8977-0973c24c6e1e" />

- Likewise object 8 has interesting info:
   <img width="885" height="245" alt="Screenshot 2025-08-20 141534" src="https://github.com/user-attachments/assets/56b3605e-6a13-403e-9bba-2e920a1e8b7d" />
   The PDF tries to drop a startup HTA using XFA/JS > persistence + potential code execution at next login.

  - The other objects dont show much information

    NB: Object 3 was referencing the shady objects(7,8) that had the jscript embedded to retrieve a file from the domain.

  - To export the suspicious file discovered from the analysis use pdf-parse:
    <img width="869" height="206" alt="Screenshot 2025-08-20 142832" src="https://github.com/user-attachments/assets/5dd8616b-33d9-4d3d-9969-d0576689928f" />

     
