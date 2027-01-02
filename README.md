# PCHide Free Proxy List

**731 free proxies that opened verified HTTPS tunnels to three different sites in the last 30 minutes.** On the block list: 2,463 addresses that showed a forged certificate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-dark.svg">
  <img src="card-light.svg" alt="Last 24 hours: 172,630 addresses checked, 3,413 passed for three sites, 1,190 offered a forged certificate." width="880">
</picture>

Updated 2027-01-02 17:15 UTC. A new run every ten minutes.

| Rack | Shelf | Now | Passed again ten minutes later | What it means | Get it |
|---|---|--:|--:|---|---|
| Elite | **Elite** | 41 | | Passed nine checks out of ten for a day or more, in 3 seconds or less; not repeated under Normal · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/elite.txt) |
| Normal | **Stable** | 81 | 70% | Passed at least twice, 30 minutes or more apart, and in 50% of checks or more · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/stable.txt) |
| Normal | **Fresh** | 609 | 21% | Passed in the last 30 minutes; not proven over time yet · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/fresh.txt) |
| Weak | Weak | 2,589 | | Passed in the last 24 hours, but slower than 5 seconds, or gone quiet after passing fewer than half of its checks · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.txt) · [JSON](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.json) · [CSV](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.csv) |
| Removed | Removed | 2,463 | | Showed a forged certificate, on 568 machines. A list to block, not to use · kept for thirty days | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/forged-certificate.txt) · [when](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/removed.csv) · [machines](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/machines.txt) |

By protocol: [HTTP 196](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/http.txt) · [SOCKS4 405](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks4.txt) · [SOCKS5 130](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks5.txt)<br>
By exit country: [ID 79](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/ID.txt) · [US 52](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/US.txt) · [IN 51](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/IN.txt) · [JP 48](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/JP.txt) · [BR 39](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BR.txt) · [BD 31](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BD.txt) · [UA 27](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/UA.txt) · [TH 21](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/TH.txt) · [RU 20](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/RU.txt) · [VN 18](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/VN.txt) · [CO 16](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/CO.txt) · [NL 16](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/NL.txt) · [all](https://themiralay.github.io/Proxy-List-World/)<br>
Everything with speed and history: [JSON](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/all.json) · [CSV](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/all.csv) · [JSON lines](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/all.jsonl) · [Clash](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/clash.yaml) · [proxychains](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/proxychains.conf) · [search and filter](https://themiralay.github.io/Proxy-List-World/)

## Use one

```bash
curl -s https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/stable.txt | shuf -n 9 | while read -r proxy; do
  curl -sf -m 10 -x "$proxy" https://www.cloudflare.com/cdn-cgi/trace && break
done
```

It asks up to nine and stops at the first that answers, because no free proxy answers every time.

Every line is `protocol://ip:port`; the three protocol files hold bare `ip:port`. No header lines, nothing to strip. There is no separate HTTPS file: every proxy here has passed an HTTPS test.

## How an address gets here

1. We ask it for tunnels to three sites that have nothing to do with each other: Cloudflare, then two of GitHub, Wikipedia, Apple, Microsoft and Python, picked at random. One that got that far is asked for the other three too: a forged certificate from any of them puts it on the block list.
2. We check every certificate that comes back, as a browser does. A real proxy only passes bytes along, so each site's own certificate arrives. A trap answers in the site's place, and cannot have that certificate.
3. Whatever passed is asked again in every run, and leaves the list 30 minutes after its last pass.
4. One forged certificate keeps the whole machine off the list for a day, with every port it has. The address that showed it stays off for thirty days, listed as removed. On 28 December 2026, 122 of 219 forging machines forged on more than one port.

Why three sites? Because traps play along with checkers. On 28 December 2026 we asked 48 of them for one site six times in a row: 33 let the first two visits through and forged the other four. Others let Cloudflare and Google through and forged GitHub.

Every run first asks the sites without a proxy. One that does not verify from here is left out, so that trouble on our side does not make a good proxy look forged. If our own line is down, the run is thrown away and the list you see stays as it was.

## What this list does not tell you

- Free proxies lose connections all the time. "Passed again" is measured, not promised: of the addresses that stood on a shelf over the last 24 hours, that many opened three sites again in the next run.
- A passed test means the proxy did not read or change those HTTPS requests. It still sees which site you visit, and a trap can wait: on 28 December 2026, one of 422 addresses that had passed showed a forged certificate minutes later. The run that caught it moved it to the rejected list. Keep certificate checks on, and send no passwords.
- We test from one place. An address that works for us can be blocked for you.

## Sources

Thank you to everyone who publishes a list that we read: [all of them by name](SOURCES.md).

<details>
<summary>489 of 491 sources answered. The 15 that gave the most working proxies in the last 24 hours</summary>

| Source | Protocol | Listed | Checked | Passed | Forged |
|---|---|--:|--:|--:|--:|
| [wuyingzhishang/proxy-checker](https://raw.githubusercontent.com/wuyingzhishang/proxy-checker/main/proxy.json) | http | 16,534 | 16,249 | 2,011 | 578 |
| [CharlesPikachu/freeproxy](https://raw.githubusercontent.com/CharlesPikachu/freeproxy/master/proxies.json) | http | 15,099 | 14,686 | 1,932 | 493 |
| [deproxy-io/free-proxy-list](https://raw.githubusercontent.com/deproxy-io/free-proxy-list/main/proxies/all.txt) | http | 3,455 | 3,116 | 1,695 | 12 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/http.txt) | http | 16,753 | 16,082 | 1,410 | 238 |
| [MADEVAL/free-proxy-list](https://raw.githubusercontent.com/MADEVAL/free-proxy-list/main/elite.txt) | http | 13,326 | 12,284 | 1,345 | 120 |
| [elliottophellia/proxylist](https://raw.githubusercontent.com/elliottophellia/proxylist/master/results/pmix_checked.txt) | http | 2,663 | 2,633 | 1,330 | 18 |
| [monosans/proxy-list](https://raw.githubusercontent.com/monosans/proxy-list/main/proxies/all.txt) | http | 2,575 | 2,566 | 1,269 | 2 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/https.txt) | http | 19,222 | 18,183 | 1,220 | 153 |
| [nguyenduytan/NDT-Proxy-Scraper](https://raw.githubusercontent.com/nguyenduytan/NDT-Proxy-Scraper/main/http.txt) | http | 10,451 | 10,182 | 1,212 | 217 |
| [bond2bill/free-proxies](https://raw.githubusercontent.com/bond2bill/free-proxies/main/proxies.txt) | http | 1,712 | 1,531 | 1,154 | 41 |
| [vmheaven/VMHeaven-Free-Proxy-Updated](https://raw.githubusercontent.com/vmheaven/VMHeaven-Free-Proxy-Updated/main/https.txt) | http | 5,625 | 5,611 | 1,146 | 58 |
| [vmheaven/VMHeaven.io-Free-Proxy-List](https://raw.githubusercontent.com/vmheaven/VMHeaven.io-Free-Proxy-List/main/https.txt) | http | 5,625 | 5,611 | 1,146 | 58 |
| [Tianndev/free-proxy](https://raw.githubusercontent.com/Tianndev/free-proxy/main/proxy/http.txt) | http | 10,595 | 10,526 | 1,112 | 70 |
| [Mohammedcha/ProxRipper](https://raw.githubusercontent.com/Mohammedcha/ProxRipper/main/full_proxies/http.txt) | http | 8,286 | 8,090 | 1,110 | 206 |
| [vmheaven/VMHeaven-Free-Proxy-Updated](https://raw.githubusercontent.com/vmheaven/VMHeaven-Free-Proxy-Updated/main/http.txt) | http | 5,903 | 5,888 | 1,058 | 61 |

All of them, with the ones that failed, are in [stats.json](stats.json).
</details>

## Something missing or wrong?

[Open an issue](https://github.com/themiralay/Proxy-List-World/issues/new/choose): a source to add, a format you need, an address that does not belong here.
