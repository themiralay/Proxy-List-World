# PCHide Free Proxy List

**795 free proxies that opened verified HTTPS tunnels to three different sites in the last 30 minutes.** On the block list: 2,425 addresses that showed a forged certificate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-dark.svg">
  <img src="card-light.svg" alt="Last 24 hours: 87,079 addresses checked, 3,616 passed for three sites, 1,155 offered a forged certificate." width="880">
</picture>

Updated 2027-01-02 03:24 UTC. A new run every ten minutes.

| Rack | Shelf | Now | Passed again ten minutes later | What it means | Get it |
|---|---|--:|--:|---|---|
| Elite | **Elite** | 40 | | Passed nine checks out of ten for a day or more, in 3 seconds or less; not repeated under Normal · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/elite.txt) |
| Normal | **Stable** | 94 | 75% | Passed at least twice, 30 minutes or more apart, and in 50% of checks or more · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/stable.txt) |
| Normal | **Fresh** | 661 | 21% | Passed in the last 30 minutes; not proven over time yet · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/fresh.txt) |
| Weak | Weak | 2,725 | | Passed in the last 24 hours, but slower than 5 seconds, or gone quiet after passing fewer than half of its checks · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.txt) · [JSON](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.json) · [CSV](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.csv) |
| Removed | Removed | 2,425 | | Showed a forged certificate, on 535 machines. A list to block, not to use · kept for thirty days | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/forged-certificate.txt) · [when](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/removed.csv) · [machines](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/machines.txt) |

By protocol: [HTTP 223](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/http.txt) · [SOCKS4 459](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks4.txt) · [SOCKS5 113](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks5.txt)<br>
By exit country: [ID 109](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/ID.txt) · [IN 61](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/IN.txt) · [US 52](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/US.txt) · [JP 44](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/JP.txt) · [BR 40](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BR.txt) · [BD 27](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BD.txt) · [TH 27](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/TH.txt) · [UA 27](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/UA.txt) · [NP 24](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/NP.txt) · [VN 21](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/VN.txt) · [CO 20](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/CO.txt) · [RU 18](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/RU.txt) · [all](https://themiralay.github.io/Proxy-List-World/)<br>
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

## The same test on other lists

We asked the big lists the same three questions. "Connected" is easy; only the certificates show who is at the other end.

| List | Tried | Passed | Forged | Forged, of those that connected |
|---|--:|--:|--:|--:|
| iplocate/free-proxy-list | 902 | 13 | 408 | 97% |
| zloi-user/hideip.me | 400 | 7 | 47 | 87% |
| TheSpeedX/PROXY-List | 1200 | 18 | 68 | 79% |
| proxifly/free-proxy-list | 1200 | 28 | 52 | 65% |
| This list, before the test was added | 400 | 15 | 26 | 63% |
| ProxyScrape/free-proxy-list | 1200 | 53 | 71 | 57% |
| roosterkid/openproxylist | 589 | 36 | 2 | 5% |
| monosans/proxy-list | 1200 | 65 | 3 | 4% |

Measured 28 December 2026, 02:58 and 05:40 UTC, from one home line, at most 200 random addresses per protocol file each time. Lists change by the hour; run the test yourself before you quote it.

## What this list does not tell you

- Free proxies lose connections all the time. "Passed again" is measured, not promised: of the addresses that stood on a shelf over the last 24 hours, that many opened three sites again in the next run.
- A passed test means the proxy did not read or change those HTTPS requests. It still sees which site you visit, and a trap can wait: on 28 December 2026, one of 422 addresses that had passed showed a forged certificate minutes later. The run that caught it moved it to the rejected list. Keep certificate checks on, and send no passwords.
- We test from one place. An address that works for us can be blocked for you.

## Sources

Thank you to everyone who publishes a list that we read: [all of them by name](SOURCES.md).

<details>
<summary>491 of 492 sources answered. The 15 that gave the most working proxies in the last 24 hours</summary>

| Source | Protocol | Listed | Checked | Passed | Forged |
|---|---|--:|--:|--:|--:|
| [wuyingzhishang/proxy-checker](https://raw.githubusercontent.com/wuyingzhishang/proxy-checker/main/proxy.json) | http | 16,534 | 16,215 | 2,186 | 578 |
| [CharlesPikachu/freeproxy](https://raw.githubusercontent.com/CharlesPikachu/freeproxy/master/proxies.json) | http | 14,359 | 14,059 | 1,694 | 519 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/http.txt) | http | 16,141 | 15,602 | 1,587 | 226 |
| [deproxy-io/free-proxy-list](https://raw.githubusercontent.com/deproxy-io/free-proxy-list/main/proxies/all.txt) | http | 3,024 | 2,662 | 1,503 | 8 |
| [proxy-radar-com/free-proxy-list](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/http.txt) | http | 9,789 | 8,894 | 1,296 | 67 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/https.txt) | http | 18,426 | 17,340 | 1,278 | 154 |
| [nguyenduytan/NDT-Proxy-Scraper](https://raw.githubusercontent.com/nguyenduytan/NDT-Proxy-Scraper/main/http.txt) | http | 9,701 | 9,508 | 1,218 | 250 |
| [MADEVAL/free-proxy-list](https://raw.githubusercontent.com/MADEVAL/free-proxy-list/main/elite.txt) | http | 12,859 | 5,567 | 1,201 | 107 |
| [vmheaven/VMHeaven.io-Free-Proxy-List](https://raw.githubusercontent.com/vmheaven/VMHeaven.io-Free-Proxy-List/main/http.txt) | http | 5,661 | 5,632 | 1,190 | 54 |
| [vmheaven/VMHeaven-Free-Proxy-Updated](https://raw.githubusercontent.com/vmheaven/VMHeaven-Free-Proxy-Updated/main/https.txt) | http | 4,814 | 4,789 | 1,184 | 53 |
| [vmheaven/VMHeaven.io-Free-Proxy-List](https://raw.githubusercontent.com/vmheaven/VMHeaven.io-Free-Proxy-List/main/https.txt) | http | 4,814 | 4,789 | 1,184 | 53 |
| [LiMingda-101212/Proxy-Pool-Actions](https://raw.githubusercontent.com/LiMingda-101212/Proxy-Pool-Actions/main/proxies.csv) | http | 16,802 | 12,984 | 1,149 | 33 |
| [bond2bill/free-proxies](https://raw.githubusercontent.com/bond2bill/free-proxies/main/proxies.txt) | http | 1,666 | 1,473 | 1,145 | 30 |
| [vmheaven/VMHeaven-Free-Proxy-Updated](https://raw.githubusercontent.com/vmheaven/VMHeaven-Free-Proxy-Updated/main/http.txt) | http | 5,326 | 5,287 | 1,145 | 53 |
| [Mohammedcha/ProxRipper](https://raw.githubusercontent.com/Mohammedcha/ProxRipper/main/full_proxies/http.txt) | http | 7,626 | 7,489 | 1,120 | 220 |

All of them, with the ones that failed, are in [stats.json](stats.json).
</details>

## Something missing or wrong?

[Open an issue](https://github.com/themiralay/Proxy-List-World/issues/new/choose): a source to add, a format you need, an address that does not belong here.
