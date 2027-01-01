# PCHide Free Proxy List

**630 free proxies that opened verified HTTPS tunnels to three different sites in the last 30 minutes.** On the block list: 1,900 addresses that showed a forged certificate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-dark.svg">
  <img src="card-light.svg" alt="Last 24 hours: 75,652 addresses checked, 3,583 passed for three sites, 1,035 offered a forged certificate." width="880">
</picture>

Updated 2027-01-01 04:35 UTC. A new run every ten minutes.

| Rack | Shelf | Now | Passed again ten minutes later | What it means | Get it |
|---|---|--:|--:|---|---|
| Elite | **Elite** | 19 | | Passed nine checks out of ten for a day or more, in 3 seconds or less; not repeated under Normal · checked 4 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/elite.txt) |
| Normal | **Stable** | 110 | 68% | Passed at least twice, 30 minutes or more apart, and in 50% of checks or more · checked 5 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/stable.txt) |
| Normal | **Fresh** | 501 | 23% | Passed in the last 30 minutes; not proven over time yet · checked 5 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/fresh.txt) |
| Weak | Weak | 2,878 | | Passed in the last 24 hours, but slower than 5 seconds, or gone quiet after passing fewer than half of its checks · checked 5 min ago | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.txt) · [JSON](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.json) · [CSV](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/weak.csv) |
| Removed | Removed | 1,900 | | Showed a forged certificate, on 513 machines. A list to block, not to use · kept for thirty days | [txt](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/forged-certificate.txt) · [when](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/removed.csv) · [machines](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/rejected/machines.txt) |

By protocol: [HTTP 232](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/http.txt) · [SOCKS4 329](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks4.txt) · [SOCKS5 69](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/socks5.txt)<br>
By exit country: [ID 80](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/ID.txt) · [US 48](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/US.txt) · [JP 47](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/JP.txt) · [IN 42](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/IN.txt) · [BR 33](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BR.txt) · [BD 22](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/BD.txt) · [UA 22](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/UA.txt) · [TH 19](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/TH.txt) · [CO 17](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/CO.txt) · [VN 17](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/VN.txt) · [NL 16](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/NL.txt) · [PK 14](https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/proxies/countries/PK.txt) · [all](https://themiralay.github.io/Proxy-List-World/)<br>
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
<summary>412 of 415 sources answered. The 15 that gave the most working proxies in the last 24 hours</summary>

| Source | Protocol | Listed | Checked | Passed | Forged |
|---|---|--:|--:|--:|--:|
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/http.txt) | http | 16,798 | 16,178 | 1,671 | 138 |
| [nguyenduytan/NDT-Proxy-Scraper](https://raw.githubusercontent.com/nguyenduytan/NDT-Proxy-Scraper/main/http.txt) | http | 10,485 | 10,338 | 1,367 | 168 |
| [Tianndev/free-proxy](https://raw.githubusercontent.com/Tianndev/free-proxy/main/proxy/http.txt) | http | 10,621 | 10,526 | 1,353 | 77 |
| [Vann-Dev/proxy-list](https://raw.githubusercontent.com/Vann-Dev/proxy-list/main/proxies/http.txt) | http | 8,088 | 7,968 | 1,114 | 157 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/https.txt) | http | 17,012 | 16,057 | 1,083 | 109 |
| [elliottophellia/proxylist](https://raw.githubusercontent.com/elliottophellia/proxylist/master/results/pmix_checked.txt) | http | 2,590 | 2,548 | 1,038 | 31 |
| [github-proxy-list.shawty.club](https://github-proxy-list.shawty.club/socks4.txt) | socks4 | 7,231 | 6,914 | 1,037 | 249 |
| [TuanMinPay/live-proxy](https://raw.githubusercontent.com/TuanMinPay/live-proxy/master/socks4.txt) | socks4 | 6,603 | 6,352 | 1,023 | 246 |
| [nguyenduytan/NDT-Proxy-Scraper](https://raw.githubusercontent.com/nguyenduytan/NDT-Proxy-Scraper/main/socks4.txt) | socks4 | 5,515 | 5,268 | 1,017 | 224 |
| [Mohammedcha/ProxRipper](https://raw.githubusercontent.com/Mohammedcha/ProxRipper/main/full_proxies/http.txt) | http | 6,459 | 6,374 | 995 | 140 |
| [proxyspace.pro](https://proxyspace.pro/socks4.txt) | socks4 | 5,576 | 5,380 | 974 | 223 |
| [proxifly/free-proxy-list](https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/protocols/http/data.txt) | http | 6,033 | 5,972 | 964 | 93 |
| [api.openproxylist.xyz](https://api.openproxylist.xyz/socks4.txt) | socks4 | 5,649 | 5,449 | 960 | 223 |
| [Vann-Dev/proxy-list](https://raw.githubusercontent.com/Vann-Dev/proxy-list/main/proxies/socks4.txt) | socks4 | 3,955 | 3,766 | 942 | 223 |
| [Cheagjihvg/simple-proxylist](https://raw.githubusercontent.com/Cheagjihvg/simple-proxylist/main/socks4.txt) | socks4 | 8,473 | 8,193 | 914 | 25 |

All of them, with the ones that failed, are in [stats.json](stats.json).
</details>

## Something missing or wrong?

[Open an issue](https://github.com/themiralay/Proxy-List-World/issues/new/choose): a source to add, a format you need, an address that does not belong here.
