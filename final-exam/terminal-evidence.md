cd /home/user/saved_files/mhs-exam
cat <<'EOF' > terminal-evidence.md
$ grep -n -i -E "HTTP/|Set-Cookie|Location" evidence/http.txt
1:GET /portal HTTP/1.1
4:HTTP/1.1 200 OK
7:POST /login HTTP/1.1
10:HTTP/1.1 302 Found
11:Location: /portal/r5j9v3c8
12:Set-Cookie: MHS_R5J9=3f5004f487c406b3d805b421; Secure; SameSite=Lax

$ cat -n evidence/access.log
     1  468374 192.0.2.90 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C8276%2CNULL%20-- HTTP/1.1
     2  553806 192.0.2.56 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
     3  240159 192.0.2.126 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
     4  173998 192.0.2.75 GET /appointments?last_name=Smith HTTP/1.1

$ file evidence/monitor.elf
evidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=f522e949f49f8020af52c79842972b4b726c28a4, for GNU/Linux 3.2.0, not stripped

$ readelf -h evidence/monitor.elf
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27

$ xxd -l 4 -p evidence/monitor.elf
7f454c46

$ strings evidence/monitor.elf | grep -E "MHS-BIN-|MHS-"
MHS-BIN-ba0111b60704d850

$ sha256sum evidence/monitor.elf
e02bba3f25af40effd4dedeb8d93b35b1a22b7ad24b4137745b4dc8b4cae22be  evidence/monitor.elf

$ cat evidence/memory-layout.txt
Buffer starts at offset 0, capacity 96 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.

$ cat evidence/memory.hex
90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 5c 77 e3 12 65 61 66 64 66 33 30 64

$ xxd -l 4 -p evidence/pharma.elf
7f454c46

$ strings evidence/pharma.elf | grep -E "https://|/tmp/|ENC:"
https://node-r5j9v3c8.example.invalid/update
/tmp/.r5j9v3c8.pid
ENC:TUhTLVJFVi01NTI5YjhhZTc3OWQ2MTg1

$ sha256sum evidence/pharma.elf
2017f925145e44849f19f755a3b58e4fa027e399decc6330f5b4aa99e46c8528  evidence/pharma.elf

$ cat evidence/ledger-tip.txt
900700

$ cat evidence/wallet_history.csv
id,type,amount_sats,height,receipt_ref,fee_sats
RR5J91,receipt,12254,900690,,0
RR5J92,receipt,70559,900691,,0
RR5J93,receipt,32571,900692,,0
TR5J91,transfer,11841,900695,RR5J91,413
TR5J92,transfer,70359,900696,RR5J92,200

$ sha256sum evidence/wallet_history.csv
499353e392786d14a5c0fff8b8b0d24ef7e2dff6460189c55f321d3febe4baae  evidence/wallet_history.csv
EOF
ls -lh terminal-evidence.md
