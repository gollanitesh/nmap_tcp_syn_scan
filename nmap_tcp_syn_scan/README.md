# Nmap TCP SYN Scan

This project demonstrates how to perform a **TCP SYN scan** using [Nmap](https://nmap.org) on a local system.

## Steps Performed

1. **Installed Nmap**
   - Downloaded and installed Nmap from the [official website](https://nmap.org/download.html).

2. **Identified Local IP Address**
   - Used `ipconfig` in Windows Command Prompt to find my IP address.
   - Example:
     ```
     IPv4 Address. . . . . . . . . . . : 192.168.1.6
     ```

3. **Performed TCP SYN Scan**
   - Ran the following command to scan only my system:
     ```bash
     nmap -sS 192.168.1.6
     ```

4. **Saved Scan Results**
   - Saved the results to a text file:
     ```bash
     nmap -sS 192.168.1.6 > my_system_scan.txt
     ```

5. **Uploaded to GitHub**
   - Created a new repository.
   - Added `my_system_scan.txt` and `README.md`.
   - Committed changes to the main branch.

## Files in This Repository

- **my_system_scan.txt** – The output from the Nmap TCP SYN scan.
- **README.md** – Project documentation.

## Notes

- TCP SYN scan is a fast and stealthy method for discovering open ports.
- Run Nmap with administrator privileges for accurate results.
- Only scan systems you own or have permission to scan.
