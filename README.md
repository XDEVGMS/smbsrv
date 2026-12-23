# smbsrv

An SMB 2.1 to 3.1.1 file server in pure Go: a library you can embed, and a
single binary server built on it. No Samba, no cgo, no external tools.

It was written for [WebKeyOS](https://github.com/XDEVGMS/WKOS) so Windows
Explorer could open its drives, and has been used there with Windows, macOS
and Linux clients.

- Dialects 2.1, 3.0, 3.0.2 and 3.1.1, with pre-auth integrity
- NTLMv2 logins over SPNEGO
- Signing (HMAC-SHA256, AES-CMAC, AES-GMAC) and encryption (AES-128/256 in
  CCM and GCM), optionally required
- Leases and durable handles, so clients can cache and survive a dropped
  connection
- Change notifications, byte range locks, share modes, server side copy
- Named streams (Zone.Identifier, Finder tags and resource forks of macOS)
- Previous Versions, for backends that keep snapshots
- Share listing over IPC$ (srvsvc, lsarpc, wkssvc), and optional WS-Discovery
  so the server shows in the Windows Network view
- Apple extensions (AAPL) for macOS: Finder info in directory listings, and
  Time Machine backups with an optional size limit
