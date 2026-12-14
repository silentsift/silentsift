SilentSift

Free, browser-based DFIR and malware triage toolkit. 32 tools. Nothing is uploaded.

Website: https://silentsift.com/en/ | Turkish: https://silentsift.com/ | German: https://silentsift.com/de/

SilentSift lets incident responders and analysts inspect logs, captures and suspicious files directly in the browser. File parsing runs locally with WebAssembly and Web Workers, so evidence files never leave your machine. No signup, no installation.

Why SilentSift
Zero upload: file-parsing modules run client-side, strict CSP (connect-src 'self') blocks outbound transfers, verifiable in DevTools, Network tab.
No account, no tracking: open a tool, drop a file, export a report, close the tab.
One place for triage: network, endpoint, mobile, mail, memory, malware, threat intel and disk tools in one interface.
Three languages: English, Turkish and German.
Tools

Network and logs

PCAP / PCAPNG analyzer
Email header analyzer
Web server and firewall log analyzer

System and device artifacts

Windows EVTX log parser
Prefetch and Amcache parser
Windows Registry hive viewer
SQLite viewer
Browser history forensics
LNK and Jump List parser
Mobile backup and WhatsApp explorer (Android and iPhone backups, chat view, deleted traces)
PST and MBOX mail archive viewer (PST, OST, MBOX, EML, deleted item recovery, BEC indicators)

Malware analysis

Base64 and Hex decoder
PE and APK static analyzer
YARA rule scanner
Office macro and PDF analyzer
PowerShell decoder and analyzer
EXE and DLL static analyzer
RAM dump triage (processes, VADs, handles, network, registry, suspicious indicators)

Threat intel and IOC

Bulk IOC extractor (defang / refang)
IOC reputation lookup
Passive DNS and SSL certificate history
Threat hunting query generator (KQL, SPL, Sigma)
IOC relationship graph
URL and phishing analyzer
Certificate and CSR decoder (X.509)
JWT decoder and security analyzer

Disk image and file analysis

File hash calculator (SHA-256 / MD5)
File signature (magic bytes) and carving tool
EXIF and file metadata viewer
Image intelligence (photo geolocation, shadow-based time check, edit traces, EXIF cleaning)
Keyword and regex search
Disk image explorer (NTFS)
Feedback

Working analysts, feedback is very welcome, especially on parser edge cases (large EVTX/PCAP files, specific Registry keys), the memory dump and mobile backup tools, and on formats you would like to see next. Open an issue in this repository.

Note

Some tools (email DNS checks, reputation lookup, certificate history, URL analysis) make external queries through our server. Local file parsing, including mail archives and mobile backups, never uploads your files. The RAM dump tool is a triage tool, not a full memory analysis framework.

License

The site is free to use. Source code is not published.

Awesome liste PR satırı (İngilizce)
- [SilentSift](https://silentsift.com/en/) - Free browser-based DFIR and malware triage toolkit. Files are parsed locally and never uploaded.

PR başlığı: Add SilentSift to online tools
PR açıklaması: SilentSift is a free, no-signup toolkit for incident responders. File parsing runs locally in the browser (WebAssembly and Web Workers) and files are not uploaded. Adding it under the online/browser tools section. Happy to adjust the wording or placement.
