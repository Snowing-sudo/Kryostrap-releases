# Security

## Supported version

Only the [latest release](https://github.com/Snowing-sudo/Kryostrap-releases/releases/latest) receives fixes.

## Reporting a problem

Please use [private reporting](https://github.com/Snowing-sudo/Kryostrap-releases/security/advisories/new) instead of a public issue. Describe what is affected and how to reproduce it. You can expect a first answer within a week.

## Checking a download

Every release lists the SHA-256 of `Kryostrap.exe`. Open PowerShell and compare it:

```powershell
Get-FileHash .\Kryostrap.exe
```

Releases cannot be changed after they are published. Kryostrap compares the same value before it installs an update.

## Official sources

This page, and the `/download` command of the Kryostrap bot. Files from anywhere else are not from us.
