# OpenTick Privacy Policy

Last updated January 2, 2027

OpenTick helps senders track image loads and link visits and schedule follow-ups in webmail. You choose whether to use tracking. Your webmail provider sends the message when you click Send. OpenTick does not use mailbox APIs or upload your message body or attachments.

## Mailbox access and your choices

The extension requests access to Gmail and Outlook webmail and the OpenTick service at installation. Other supported mail sites require optional permission. You can enable individual providers in Settings or grant access to all supported providers together. On first setup, choosing to enable all supported mailboxes also enables open tracking and “Apply on Send”. Link tracking is off by default.

On authorized mail pages, the extension locates compose controls and displays tracking status. Use Settings to choose open tracking, link tracking, default reminders and whether to apply your choices automatically when sending. Use the controls beside Send to turn tracking on or off for a draft and choose a reminder. To send without either feature, turn tracking off and choose “No follow-up”. You can change site access in your browser.

## What the extension processes

For tracking and reminders, OpenTick processes the subject, sender account, recipient addresses, webmail site and page path, timestamps, selected settings and follow-up status. To display activity and detect replies where supported, it checks message identifiers, subjects, sender details, tracking references and automatic-reply indicators locally. It observes draft changes to avoid applying tracking to an outdated draft. It does not read attachments.

Before syncing, the extension encrypts record details, including subjects, addresses, page paths and reminder settings, on your device using AES-GCM. It stores decrypted records, settings, activity, exclusions and a short operations log in browser storage. Desktop alerts may display subjects and addresses. You can turn alerts off in Settings.

Each installation generates a recovery key. The extension sends a derived authentication token over HTTPS and keeps the key on your device. The service uses a derived account identifier to group records. Anyone with the recovery key can access your records. An exported configuration backup contains the key in readable form. Protect backups and CSV files. Google sign-in and Google Drive backup are disabled.

## What happens when a message is tracked

Open tracking adds a small, invisible image to the draft. Loading the image can register an open signal. Link tracking replaces up to 25 eligible links with tracking URLs. For those links, the destination addresses are also sent to the server and stored in readable form. Avoid tracking confidential links. A visit can be recorded when the tracking URL loads. The service then redirects the browser to the stored destination automatically.

OpenTick does not automatically add a visible tracking disclosure to the email. Senders should inform recipients and obtain consent where required. Recipients can block remote images and avoid opening tracked links. Image proxies, security scanners and automated requests can generate signals. A signal cannot establish that a particular person read the message.

## Server processing and service providers

OpenTick uses Cloudflare Workers and D1 for HTTPS requests, application processing and storage. Cloudflare receives technical connection information, including IP addresses. The service stores encrypted records, random message and link identifiers, timestamps, activation status and the destinations of tracked links. For active records, it may store the event time, image load or link visit, tracking code, country code supplied by Cloudflare and a broad request classification such as mobile, proxy, automated or unknown. The extension filters recognized automated and proxy signals from activity counts.

The current extension disables same-network filtering for new records. For older records created with this option, the server may compare a hash derived from the request IP address, an account identifier and a server secret with the stored network hash. The tracking database does not store raw IP addresses.

OpenTick uses this information to provide tracking, synchronization, reminders and account access. We do not sell personal information or use it for advertising, unrelated profiling or credit decisions. The extension includes no third-party analytics or advertising SDKs. OpenTick follows the Chrome Web Store User Data Policy, including its Limited Use requirements.

## Retention, exclusion and deletion

Records remain until deleted, subject to service capacity. The service supports up to 100 mail records per recovery key and 200 events per message. A sync retrieves up to 1,000 recent events.

Use “That was me” or “Exclude” to hide an individual signal on this device. Undo this under Settings → Excluded signals. Exclusion leaves the server event in place.

Turning off tracking does not delete existing records or deactivate previously sent links. Deleting a record removes its associated links and events from active storage. Its tracking links will stop working.

Use Settings → Advanced settings → Delete all records to erase the records for your recovery key and clear the corresponding local history. Other devices using that key reflect the deletion on their next sync. Settings, the recovery key and files you downloaded remain. Provider-managed backups may persist until they expire under the provider’s retention schedule.

## Permissions

Site access and scripting let OpenTick add compose controls and activity markers on authorized webmail sites. Request-blocking rules reduce self-generated signals. Browser storage keeps local state, alarms schedule synchronization and reminders, and notifications display alerts.

## Contact

For privacy questions or deletion requests, please use the developer contact or Support section on the OpenTick browser extension store listing.
