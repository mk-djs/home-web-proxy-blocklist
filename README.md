# Home Web Proxy Blocklist

A curated DNS blocklist for AdGuard Home.

## Purpose

This list blocks known browser-based web proxies, web unblockers and proxy-directory websites that may be used to bypass network-level website restrictions.

## Compatibility

- AdGuard Home
- AdGuard DNS
- AdGuard-compatible DNS filtering

## Installation

Add the raw `web-proxies.txt` URL to AdGuard Home:

1. Open AdGuard Home.
2. Go to **Filters → DNS blocklists**.
3. Select **Add blocklist → Add a custom list**.
4. Enter the raw GitHub URL for `web-proxies.txt`.

## Scope

This list focuses on browser-based proxy services. It is not intended to block all VPN services, encrypted DNS providers or Tor.

Tailscale and Proton VPN are deliberately excluded.

## Maintenance

Domains are reviewed and updated as necessary. False positives and suggestions for additional domains can be reported through GitHub Issues.

## Disclaimer

Blocking is based on domain names. Some services may change domains, and blocking a domain may affect other services hosted on that domain.

## Acknowledgements

Special thanks to [HaGeZi](https://github.com/hagezi) for maintaining excellent DNS blocklists and for the research that helped inform this project.

This project uses selected domain references from HaGeZi's Encrypted DNS/VPN/Tor/Proxy Bypass list as a starting point. The domains have been selectively reviewed and adapted for this project's narrower focus on browser-based web proxies.

Original project: https://github.com/hagezi/dns-blocklists
