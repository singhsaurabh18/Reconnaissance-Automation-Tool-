
# R3CON-X

R3CON-X is a recon automation script for bug bounty and security testing workflows.
It chains common recon tasks into one command and stores output in a per-domain folder.

## Features

- Subdomain enumeration with Subfinder, Assetfinder, and Amass
- Optional parallel subdomain enumeration
- Subdomain takeover checks with Subzy
- Live host probing with Httpx
- Crawling and JS URL extraction with Katana
- Resume support for interrupted scans
- Report generation in txt, json, or csv

## Requirements

### Python

- Python 3.8+
- Packages from requirements.txt

### External tools

- subfinder
- assetfinder
- amass
- subzy
- httpx
- katana

Install Go-based tools:

```bash
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/tomnomnom/assetfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/LukaSikic/subzy@latest
```

For Amass:

- Linux: install with your package manager or Go
- Windows: install with Go or use a release binary and add it to PATH

## Installation

```bash
git clone https://github.com/saurabhsingh-26/R3CON-X.git
cd R3CON-X
python -m venv .venv
```

Activate virtual environment:

- Linux/macOS:

```bash
source .venv/bin/activate
```

- Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Basic scan:

```bash
python recon.py -d example.com
```

Parallel subdomain enumeration:

```bash
python recon.py -d example.com -P
```

Skip selected modules:

```bash
python recon.py -d example.com --skip amass katana
```

Resume interrupted scan:

```bash
python recon.py --resume example.com
```

Generate JSON report:

```bash
python recon.py -d example.com -o json
```

Show all options:

```bash
python recon.py --help
```

## Output Structure

Each scan creates a folder named after the target domain:

```text
example.com/
	subfinder.txt
	assetfinder.txt
	amass.txt
	subdomains.txt
	subdomain_takeover.txt
	vulnerable_subdomains.txt      # only if findings exist
	httpx.txt
	live.txt
	report.txt|report.json|report.csv
	katana/
		katana.txt
		js-only.txt
```

## Useful Flags

- -d, --domain: target domain
- -P, --parallel: run subdomain enumeration in parallel
- -t, --threads: custom thread count
- --skip: skip one or more modules
- --resume: continue from previous saved state
- -o, --output: report format (txt, json, csv)
- --amass-timeout: amass timeout in minutes
- --subzy-concurrency: subzy concurrency
- --httpx-ports, --httpx-threads, --httpx-timeout: httpx tuning
- --katana-depth, --katana-concurrency, --katana-rate-limit: katana tuning

## Troubleshooting

- If tools are detected as missing after installation, ensure your Go bin folder is in PATH.
- Amass and Katana can take longer on large targets.
- Use --resume after interruption to continue without losing completed steps.

## Legal and Safety

Run this tool only on targets you are explicitly authorized to test.

## Author

Saurabh Singh


