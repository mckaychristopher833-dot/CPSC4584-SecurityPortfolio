# Final exam

Exam ID: MHS-F26-R5J9V3C8

## 08 Web traffic
08.status: 302
08.cookie: MHS_R5J9
08.token: 3f5004f487c406b3d805b421
08.redirect: /portal/r5j9v3c8
08.missing: HttpOnly

## 09 SQL evidence
09.event: 468374
09.input: ' UNION SELECT NULL,8276,NULL --
09.source: 192.0.2.90
09.tautology: 553806
09.normal: 173998

## 10 Binary inspection
10.magic: 7f454c46
10.entry: 0x401020
10.machine: Advanced Micro Devices X86-64
10.marker: MHS-BIN-ba0111b60704d850
10.hash: e02bba3f

## 11 Memory evidence
11.boundary: 96
11.return: 0x12e3775c
11.nops: 21
11.outside: 16
11.marker: eafdf30d

## 12 Reverse engineering
12.magic: 7f454c46
12.network: https://node-r5j9v3c8.example.invalid/update
12.path: /tmp/.r5j9v3c8.pid
12.decoded: MHS-REV-5529b8ae779d6185
12.hash: 2017f925

## 13 Ledger evidence
13.hash: 499353e3
13.total: 115384
13.unmatched: RR5J93
13.confirmations: 8
13.fee: 413
