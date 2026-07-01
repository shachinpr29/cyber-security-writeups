# MD2PDF — TryHackMe Writeup

**Category:** Web / Server-Side Attack
**Tools used:** Nmap, ExifTool, Gobuster

## Introduction

The room hosts a website that converts a `.md` file into a `.pdf` file. That conversion pipeline is the actual attack surface — the goal is to abuse it to grab the flag.

## Step 1 — Recon with Nmap

```bash
sudo nmap -sV -Pn <IP_Target>
```

![Nmap scan results](images/md2pdf/step1-nmap.png)

Scanning the target revealed two open ports:

- **Port 80** — standard HTTP web traffic
- **Port 5000** — also web traffic, but the kind normally reserved for local development / internal server communication, meant to be reachable only by legitimate authenticated users

## Step 2 — Fingerprinting the PDF Converter

I typed sample Markdown into the site — headers with `#`, plus a few other formatting symbols — and downloaded the converted PDF.

![Sample Markdown → PDF conversion](images/md2pdf/step2-conversion.png)

```bash
exiftool <file_or_doc_name>
```

![ExifTool metadata output](images/md2pdf/step2-exiftool.png)

Running ExifTool against the downloaded PDF exposed its metadata. The creator field pointed to **wkhtmltopdf** — an open-source CLI tool that renders HTML into documents. A quick search confirmed it: this is the weak point in the site, since anything the tool renders from our Markdown input effectively runs server-side.

## Step 3 — Testing HTML Injection

Since `wkhtmltopdf` renders HTML, I tried embedding an `<iframe>` tag inside the Markdown input.

![iframe injection attempt](images/md2pdf/step3-iframe.png)

The server responded with a bad gateway error — the site wasn't rendering the tag this way, at least not directly through port 80.

## Step 4 — Directory Enumeration with Gobuster

```bash
gobuster dir -u http://<ip>/ -w /usr/share/wordlists/dirb/common.txt
```

![Gobuster directory scan](images/md2pdf/step4-gobuster.png)

This turned up an `/admin` directory. Admin panels like this are normally locked down from outside access — but port 5000, spotted during recon, was still open and unaccounted for.

## Step 5 — Server-Side Attack

![Flag captured](images/md2pdf/step5-flag.png)

> **Note to self:** this is the thinnest part of the original writeup — the exact query/payload used to chain the `/admin` path with port 5000 wasn't spelled out. Worth filling in the specific request here before publishing, so readers can actually reproduce the final step.

Combining the rendering behavior from Step 3 with the internal `/admin` service on port 5000 gave the path to the flag.

---

*Originally published on [Medium](https://medium.com/@shachinpr29/md2pdf-a57938883ccc)*
