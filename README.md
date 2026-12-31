# TLinkCheck

Check a URL with VirusTotal before opening it in your browser.

**[Download TLinkCheck 1.6.6 for Windows x64](https://github.com/T3GB/TLinkCheck/releases/download/v1.6.6-setup.1/TLinkCheck-Setup.exe)** · 4.24 MiB

## First scan

1. Run **TLinkCheck-Setup.exe** and open Settings.
2. Enter your VirusTotal API key.
3. Paste a link and review the scan results.

| Default shortcut | Action |
| --- | --- |
| **Ctrl + L** | Open the dashboard to enter a link |
| **Ctrl + K** | Check the last copied link |

Check Settings for your active shortcuts if another app uses these keys.

**Privacy** · Only submit URLs you can share with VirusTotal. Keep private sign-in links and access tokens out of scans.

## Updates and verification

Open **Settings** and select **Check for updates**. You can also browse the [release history](https://github.com/T3GB/TLinkCheck/releases).

<details>
<summary>Verify TLinkCheck 1.6.6 with SHA-256</summary>

Run this command in PowerShell from your download folder and compare the result with the hash below.

```powershell
(Get-FileHash .\TLinkCheck-Setup.exe -Algorithm SHA256).Hash
```

`2bce0585871d24d380f4ab71ee9c0aa53f045c5d307745f6e2aa8cc87e998fa3`

</details>
