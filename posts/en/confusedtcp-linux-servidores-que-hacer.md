# ConfusedTCP: The Linux Flaw That Can Take Down Your Server

If you manage a Linux server, even a small one in the cloud, it is worth checking its kernel these days. On December 29, 2026, [ConfusedTCP](https://www.openwall.com/lists/oss-security/2026/12/29/9) was published, a flaw that lets a remote attacker corrupt system memory without a user or password.

It is registered as CVE-2026-157840. What has been shown in close to real conditions is **crashing the server**.

## Who is affected

- **Servers with both IPv4 and IPv6 active** and an open TCP port, such as a website.
- **Kernels since version 3.6**, from 2012, until they get the fix.
- **Normal configurations.** One of the attack routes works with default values from kernel 5.12 onwards.

## What happens inside

When a packet is too big for the network, a machine along the way replies with an error message. The kernel uses that notice to adjust the size.

ConfusedTCP takes advantage of a forged notice. The kernel receives it over IPv4 but applies it to an IPv6 connection, and ends up reading memory it should not.

## How serious it is in practice

The attack is not instant. In the published test, against Ubuntu 24.04 with nginx, the server went down after 48 minutes, and that route needs about 40 GB of traffic.

Code execution was also achieved, but **only in a lab**, with a kernel protection turned off and data supplied in advance. At the time of writing there were no confirmed real attacks, and the researcher had not published the proof of concept.

## Which versions fix it

- **Official kernel:** 7.4, 7.3.11 and 6.18.71. On December 30, versions 6.12.124, 6.6.167 and 6.1.197 [were added](https://corgea.com/research/confusedtcp-linux-kernel-icmp-ipv6-type-confusion-cve-2026-157840-december-2026).
- **Debian 12 and 13:** security packages are available, according to its [tracking page](https://security-tracker.debian.org/tracker/CVE-2026-157840).
- **Ubuntu:** on December 31 it was still listed as vulnerable, with high priority and [fixes in progress](https://ubuntu.com/security/CVE-2026-157840) for the newest versions.
- **Red Hat:** it rates the flaw as [important](https://access.redhat.com/security/cve/cve-2026-157840).

This status changes quickly, so check your distribution's page before deciding.

## What to do, step by step

First look at which kernel is running:

<pre class="code-block"><code>uname -r</code></pre>

That number does not always match the official kernel, because each distribution applies its own patches. Compare it with your distribution's notice. Then update and **reboot**, because installing the package without rebooting leaves the old kernel running.

If there is no fix for your system yet, the researcher suggests blocking the forged notices:

<pre class="code-block"><code>sudo iptables -I INPUT ! -i lo -p icmp \&#10;  --icmp-type destination-unreachable \&#10;  -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP</code></pre>

Keep in mind that this rule is lost on reboot and does not cover containers with their own IPv4 address. Try it first on a server that is not critical.

## Tips

- **Start with what is exposed to the internet.** Internal machines can wait a little.
- **If you use managed hosting**, ask the provider whether they have updated.
- **Turn on automatic security updates** and schedule a window for reboots.

## Conclusion

ConfusedTCP is no reason to panic, but it is a reason to check today. Look at your kernel, apply the fix when your distribution publishes it and reboot. It takes a few minutes, compared with a server that goes down without explanation.
