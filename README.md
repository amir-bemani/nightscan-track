# NightScan Track

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0f4c81?style=flat-square&logo=github)](https://amir-bemani.github.io/nightscan-track/)
[![Live Uptime Check](https://github.com/amir-bemani/nightscan-track/actions/workflows/uptime-healthcheck.yml/badge.svg)](https://github.com/amir-bemani/nightscan-track/actions/workflows/uptime-healthcheck.yml)
[![Regulatory Scope](https://img.shields.io/badge/EU%20MDR-Non--SaMD%20Workflow-059669?style=flat-square)](https://amir-bemani.github.io/nightscan-track/)

**Live Interactive Prototype:** https://amir-bemani.github.io/nightscan-track/

NightScan Track is an interactive, zero-dependency clinical workflow web application designed for overnight emergency CT handovers between rural Bavarian emergency departments (*Grund- und Regelversorger*, ZNA) and remote teleradiology hubs (Hub München with StrlSchV §123 backup failover to Hub Nürnberg).

Built as the Phase 3 testable MVP prototype for the **Digital Health Innovation Project (DHIP Winter 2026)** at **SRH University (Campus Fürth)**, M.Sc. Digital Health - Data Analytics.

## Key Capabilities

- **Live Overnight CT Queue & Circular SLA Timers:** Persistent master-detail worklist with real-time 1-second ticking countdown rings for doctor-set priority windows (`Code Stroke <=20m`, `Head Trauma <=30m`, `Urgent Acute <=45m`).
- **4-Stage Delivery-Style Tracker:** Transparent stage progression (`1. Ticket Sent -> 2. Scan Received -> 3. Reading Now -> 4. Report Ready`) eliminating repeated 03:00 status phone calls.
- **60-Second Rapid CT Intake Drawer:** Interactive anatomical region selector with 1-click clinical presets and zero legal/GDPR form clutter during emergency handovers.
- **Role-Adaptive Clinical Views:** True permission separation between **ED Physician (Dr. Lukas Weber)** and **Remote Radiologist (Dr. Bauer, Hub München)**, including study claiming and modality-specific structured reporting templates.
- **Operational SLA Failover & Closed-Loop Morning Revisions:** 1-click escalation of overdue scans to Backup Hub Nürnberg (`StrlSchV §123`) with live hub-routing visualization, plus side-by-side 07:10 senior addendum diffs requiring active ED sign-off.
- **Executive Shift ROI & Audit Export:** Live hospital-management telemetry drawer with 1-click export for the `07:30 Frühbesprechung` and `StrlSchV §123` audit trail.
- **Responsive Desktop & Mobile Design:** Includes Obsidian Night-Shift Dark Mode for dim-lit 03:00 clinical rooms and a native-style 4-tab bottom navigation bar on mobile devices.

## Regulatory & Privacy Architecture (Strict Non-SaMD)

- **EU MDR 2017/745 & MDCG 2019-11:** Pure communication and operational SLA timer layer. Performs zero diagnostic AI scoring, zero image analysis, and zero automated clinical triage.
- **GDPR Art. 28 & 32:** Transmits pseudonymized case identifiers (*Fallnummer*) and workflow status metadata only; DICOM pixel data remains inside the hospital's existing certified PACS/VPN.
- **German StrlSchG §14 & StrlSchV §123:** Immutable timestamped audit trail supporting statutory documentation without adding checkboxes to the 03:00 intake form.

## Automated Uptime Monitoring

This repository runs a scheduled GitHub Actions health-check workflow (`.github/workflows/uptime-healthcheck.yml`) every 6 hours to verify HTTP 200 availability and content integrity of the live GitHub Pages deployment.

## Project Team & Credits

- **Amirhossein Bemani Vandish** ([@amir-bemani](https://github.com/amir-bemani)) - Workflow & Prototyping Lead (Lead Web App Developer)
- **Omar Khaled Hassan Abdrbuo** - Product Owner
- **Ifroon Griffin** - Agile Coach
- **Elham Saadati** - Research & Solution Lead
- **Module Supervisor:** Prof. Dr. Clifford Sell (SRH University, Campus Fürth)

> *Note: All patient cases, timestamps, and hub metrics in this prototype are simulated for academic concept testing and stakeholder validation.*
