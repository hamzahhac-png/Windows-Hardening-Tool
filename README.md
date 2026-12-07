# WinGuard – Windows Hardening Tool

## Overview
WinGuard is a PowerShell tool that audits and hardens Windows 11 using Microsoft Security Baseline and advanced security controls.

## Features
- 15 security controls
- Read-only Audit mode
- Automated remediation
- Security scoring
- Timestamped reports
- Before-and-after security comparisons

## Requirements
- Windows 11 Enterprise
- PowerShell 5.1
- Administrator privileges
- Windows test virtual machine

## How to Run

Audit mode:

`.\Harden-Windows.ps1`

Apply mode:

`.\Harden-Windows.ps1 -Mode Apply`

## Test Results

| Metric | Before | After |
|---|---:|---:|
| Security score | 58/100 | 96/100 |
| Baseline controls | 8/10 | 10/10 |
| Advanced controls | 0/5 | 4/5 |
| Overall rating | NEEDS WORK | STRONG |

All three firewall profiles were manually verified. Security settings were re-audited after rebooting.

## Limitations
- BitLocker is audit-only and remained disabled.
- LSA protection requires a reboot.
- Apply mode should be used only in an authorized test environment.

## Acknowledgments
Developed for IS2083 Advanced Scripting at UT San Antonio using the instructor-provided starter script. ChatGPT assisted with code implementation, troubleshooting, and documentation.
