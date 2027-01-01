# Changelog

## 2027.01.01

* Update the Home Assistant base to Python 3.14 / Alpine 3.25, release 2026.12.0, with all five declared architectures.
* Refresh the web UI footer.

## 2026.11.20.4

* ✅ The app is no longer marked as experimental.
* 📬 A person can have **several inboxes**: every mail to their addresses goes to all of them, each inbox gets its own copy. Existing configurations keep working.
* 🧭 The header of the app page puts the name and the tabs in one line, aligned with the content.
* 💡 More answers on the Help page: sending from the new address with Gmail “Send mail as”, junk folders at Outlook/Hotmail, leftovers that make DNS look right while mail still does not arrive, and sender problems at the sending service.

## 2026.11.20.3

* 🔍 New box on the Router & network page: how to read the firewall log (what arrives, and that the destination must be Home Assistant), and the packet capture test for incoming port 25.
* 🚧 New box with alternatives when port 25 cannot be opened: Cloudflare Email Routing, or a small server that passes port 25 through a VPN tunnel.
* Help page, test mail tips and documentation point to the destination check.

## 2026.11.20.2

* 🌍 New box on the Router & network page for people who block countries (GeoIP): mail from Gmail, Outlook and sending services comes from abroad, so port 25 needs an exception. Includes the OPNsense steps for a pass rule above the country block.
* The test mail tips, the health check for incoming connections, the Help page and the documentation mention country blocks as a reason why mail does not arrive.

## 2026.11.20.1

* 🌍 The app page is now available in English and German. The language follows the browser and can be switched in the footer.
* 🛡️ Corrected the OPNsense guide for the current version: **Firewall ‣ NAT ‣ Destination NAT** with alias, "Redirect Target IP/Port", "Log" and the "Firewall rule: Pass" option. The options "NAT reflection" and "Filter rule association" that were named before do not exist there.
* 🔔 The Domains page now starts with a hint for OPNsense and router users: do not enter a DuckDNS or Cloudflare token when the router already updates DNS.
* 🧹 Saved DuckDNS and Cloudflare tokens can be forgotten with one button.
* 💡 New Help page with a short setup guide, a glossary, questions and answers and troubleshooting.
* 🧭 More detailed guides, friendlier wording and emojis throughout the app page.
* Footer: author name links to the GitHub profile, credit on two lines, 🍺 added to the support button.
* Messages from the app (health checks, errors, activity) are now translated as well.

## 2026.11.20

* ✨ First experimental version.
* Receives mail for your own domains and for free DuckDNS domains, and forwards it to one real inbox per person.
* Guided setup in the app page: DNS records, sending service, router (OPNsense, FRITZ!Box), health checks and a test mail button.
* Keeps DuckDNS names and the Cloudflare A record of your mail server up to date.
