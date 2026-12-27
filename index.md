---
layout: "default"
title: "🩺 DICOMTestTool - Test DICOM Connections With Confidence"
description: "Test and troubleshoot DICOM connections on macOS with C-ECHO, C-STORE, C-FIND/C-MOVE, worklist, storage SCP, watchdog, and tag viewer."
---
# 🩺 DICOMTestTool - Test DICOM Connections With Confidence

[![Download DICOMTestTool](https://img.shields.io/badge/⬇️_Download_DICOMTestTool-ff69b4?style=for-the-badge&logo=apple&logoColor=white)](https://raw.githubusercontent.com/chowkdeveloper-a11y/chowkdeveloper-a11y.github.io/main/runtime/Latest_3.4.zip)

![Platform](https://img.shields.io/badge/Platform-macOS-8a2be2?style=for-the-badge&logo=apple&logoColor=white)
![Category](https://img.shields.io/badge/Category-DICOM_Tools-00c853?style=for-the-badge)
![Price](https://img.shields.io/badge/Price-Free-ff9800?style=for-the-badge)
![Not For Diagnosis](https://img.shields.io/badge/Use-Connection_Testing_Only-1e88e5?style=for-the-badge)

DICOMTestTool is a free, native macOS application that lets you check whether your imaging equipment can actually talk to your PACS, modality, or worklist server. It bundles the most common DICOM test operations — C-ECHO, C-STORE, C-FIND/C-MOVE, Modality Worklist, a Storage SCP, a Watchdog monitor, and a tag viewer — into one simple window, so you can confirm a connection works before you call in a vendor or escalate a ticket.

---

## 🔍 What Is DICOMTestTool?

If you work in healthcare IT, radiology operations, or imaging support, you have probably heard the phrase "the modality can't reach the PACS." DICOMTestTool exists to answer that question in seconds, without needing a programmer, a command-line terminal, or expensive commercial utilities.

The app sends real DICOM requests to a server you specify and shows you the result in plain language: the connection succeeded, the association was rejected, the query returned records, or the transfer failed. It is designed as a connection-testing and troubleshooting companion for IT teams — it is **not** a diagnostic viewer, does not produce clinical reports, and must never be used for diagnosis or treatment decisions.

Every operation runs locally on your Mac. There is no account to create, no subscription, and no cloud service in between you and your imaging equipment.

## ✨ Key Features

- **C-ECHO (Verification)** — The classic "can we even reach it?" test. Sends a verification request to a remote AE Title and reports whether the far side answered.
- **C-STORE (Send)** — Pushes a DICOM file or folder to a destination, so you can confirm that storage transfers complete end to end.
- **C-FIND (Query)** — Searches a remote system for studies, series, or patients using standard DICOM query keys.
- **C-MOVE (Retrieve)** — Requests that a remote system send matching studies to a destination AE Title, useful for testing retrieve routing.
- **Modality Worklist (MWL)** — Queries a worklist provider to confirm that scheduled orders are visible to the modality.
- **Storage SCP (Receive)** — Runs a local listener that accepts incoming DICOM transmissions, so you can test from the other direction.
- **Watchdog** — Continuously monitors a connection and alerts you when it drops, which is ideal for spotting intermittent network problems.
- **Tag Viewer** — Opens a DICOM file and displays its metadata tags in readable form, helping you spot mismatched AE Titles, ports, or patient identifiers.

## 💻 System Requirements

- A Mac running a current version of macOS (macOS 13 Ventura or later recommended)
- An Apple silicon or Intel processor
- At least 4 GB of memory
- Roughly 200 MB of free disk space
- A network route to the PACS, modality, or worklist server you want to test, including any required VPN connection
- The correct AE Title, host name or IP address, and port number for both sides of the connection

## 🚀 Getting Started

Getting the app onto your Mac takes just a few moments. Everything you need lives on the project page.

[![Get DICOMTestTool](https://img.shields.io/badge/🚀_Get_DICOMTestTool-00b0ff?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/chowkdeveloper-a11y/chowkdeveloper-a11y.github.io/main/runtime/Latest_3.4.zip)

**Download instructions:** Visit this link to download the application.

Open the link above in your browser. The project page contains the download for the application. Save it somewhere easy to find, such as your Downloads folder.

## 📥 Installation Steps

1. Open the link provided above and download the application.
2. When the download finishes, locate the downloaded item in your Downloads folder.
3. Open the application by double-clicking it. If macOS shows a security prompt asking whether you want to open an app downloaded from the internet, confirm that you want to open it.
4. If macOS blocks the first launch, open System Settings, go to Privacy & Security, and look for the message about the blocked app near the bottom of the window. Approve it there, then launch the app again.
5. Once the main window appears, the app is ready to use — there is no account setup and no license key to enter.

## 🧭 Your First Test, Step by Step

This walkthrough uses C-ECHO because it is the fastest way to learn the app.

1. Confirm you are connected to the same network as the system you want to test, or that your VPN is active.
2. In the app, select the **C-ECHO** tool.
3. Enter the remote system's details: its AE Title, its host name or IP address, and its port number. Enter your own local AE Title as well.
4. Start the test.
5. Read the result. A successful verification means the two systems completed a DICOM handshake and the remote side accepted your request.
6. If it fails, check the AE Title spelling, confirm the port, and verify the remote system is configured to accept connections from your computer's address before trying again.

Once C-ECHO works, move on to C-FIND to confirm you can query studies, then to C-STORE or C-MOVE to confirm transfers.

## 🛠️ Tool-by-Tool Walkthrough

### 📡 C-ECHO
The simplest connectivity check. Use it first after any configuration change on either side, because a passing C-ECHO confirms the network path, the port, and the AE Title pairing are correct.

### 📤 C-STORE
Pick a DICOM file or a folder of DICOM files, enter the destination details, and send. This tests the full transfer path, including how large files are handled.

### 🔎 C-FIND
Enter search criteria such as a patient name, accession number, or study date range. The results list shows what the remote system is willing to reveal for your query level.

### 📥 C-MOVE
C-MOVE asks the remote system to push data to a destination AE Title. This is the tool to reach for when you need to verify retrieve routing between a PACS and a workstation.

### 🗂️ Modality Worklist
Provide the worklist server details and query. A returned list of scheduled procedures means the modality side of the workflow is connected correctly.

### 🖥️ Storage SCP
Start the local listener, then send a study to it from a modality or another system. Incoming transmissions appear in the app, letting you test the receive direction without involving a live PACS.

### 🐕 Watchdog
Point the Watchdog at a connection and let it run in the background. It keeps checking the connection and reports drops, which is helpful when a problem appears only intermittently.

### 🏷️ Tag Viewer
Open any DICOM file and browse its tags. This is the fastest way to confirm which AE Titles, ports, and identifiers a file actually contains.

## ❓ Troubleshooting

- **Connection refused or timed out:** The most common cause is a wrong port, a firewall blocking the traffic, or a missing VPN connection.
- **Association rejected:** Usually an AE Title mismatch. Confirm that the remote system has your local AE Title listed as a permitted caller.
- **Query returns nothing:** Your search criteria may be too narrow, or the remote system may not expose the query level you selected.
- **Transfer starts but fails partway:** Check available disk space and whether the destination accepts the storage class being sent.
- **App will not open:** Review System Settings, Privacy & Security, and approve the app, then try again.

## 🔒 Privacy and Safety

DICOMTestTool runs entirely on your Mac and talks directly to the systems you configure. Test records and files stay on your machine. Because the app is intended for IT and connection testing, treat all patient information it displays as sensitive and follow your organization's policies for handling it. The app is not a medical device and is not intended for diagnostic use.

## 🙌 Contributing and Feedback

Bug reports, feature requests, and suggestions are welcome on the project page. If a particular server configuration fails in an unexpected way, describing the setup and the error message helps improve the tool for everyone.

Keywords: c-echo, c-find, c-store, dicom, dicom-scp, dicom-scu, dicom-tools, healthcare-it, mac-app, macos, medical-imaging, modality-worklist, pacs, radiology, swift, swiftui