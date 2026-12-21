# Privacy Policy for Veyra Guard

Last updated: December 21, 2026

Veyra Guard ("the extension") is a browser extension that scans files and download links directly inside your browser before they are saved to your device.

## Data Processing & Local-First Design
- No accounts, sign-in, ads, analytics, or tracking are used.
- The developer does not operate any server that receives your files, scan history, browsing history, or API keys.
- File content, headers, magic bytes, SHA-256 hashes, and heuristic checks are processed locally in your browser memory.

## Threat Intelligence Feeds & YARA Rules
- The extension periodically downloads public malware hash lists, malicious URL lists (MalwareBazaar, URLHaus, OpenPhish), and open-source ReversingLabs YARA rules to perform local matching inside your browser. These requests do not send your personal data or files.

## Optional Third-Party APIs (BYOK)
- If you voluntarily enter your own VirusTotal or Abuse.ch API key in Settings, your browser sends requests directly to those third-party services (such as file SHA-256 hashes, URLs/domains, or—only for automatic program/archive uploads when enabled or when you manually click upload—file samples). Those requests are governed by each service's own privacy policy.
- You can disable automatic uploads or remove your API keys at any time in Settings.

## Local Storage
- Settings, language preference, recent scan results, cached threat lists, and optional user-provided API keys are stored only inside your browser (`chrome.storage` / IndexedDB) and can be cleared anytime or removed by uninstalling the extension.

## Contact
- For privacy inquiries, please contact the publisher via the support contact listed on the extension's store listing page.
