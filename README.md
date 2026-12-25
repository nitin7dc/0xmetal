# 0xmetal

A security-first cheatsheet for running Linux on bare metal: hardening, operating and
recovering servers you can physically touch.

Read it at **https://0xmetal.pages.dev**

![The 0xmetal index page](.github/screenshots/index.png)

![Applying a firewall with an auto-rollback timer](.github/screenshots/firewall.png)

Plain HTML and one stylesheet. No JavaScript, no build step, no trackers, no fonts or
images fetched from anywhere. Open `index.html` from disk and it works.

## Sections

| | | |
|---|---|---|
| `0x00` first boot | `0x06` systemd | `0x0c` hardware |
| `0x01` ssh | `0x07` network | `0x0d` incident |
| `0x02` access | `0x08` audit | `0x0e` triage |
| `0x03` firewall | `0x09` patching | `0x0f` containers |
| `0x04` kernel | `0x0a` secrets | |
| `0x05` disks | `0x0b` backup | |

Targets are Debian 12+ and Ubuntu 22.04+. RHEL-family differences are noted where they
matter.

## Read it

```sh
git clone https://github.com/nitin7dc/0xmetal.git && cd 0xmetal
open index.html                      # or xdg-open, or lynx
python3 -m http.server 8000          # if you prefer http://localhost:8000
```

To host it, serve the directory as static files. `_headers` sets the response headers on
Cloudflare Pages and Netlify. On hosts that ignore that file (GitHub Pages), the
`Content-Security-Policy` meta tag in every page still applies.

## How a block reads

- Commands run as root on the server unless the block is labelled otherwise.
- Cyan text is a placeholder. Replace it.
- A green `verify` block follows a change. It is the command that proves the change is live.
- Tags mark risk: `lockout` (you can cut off your own access), `destroys data`, and
  `reboot` / `outage`.

## Rules for contributions

1. **No JavaScript, no external requests.** The content policy is `default-src 'none'` and
   stays that way. No inline styles either.
2. **Every change ships with its verify step.** If you cannot say how to check it, it is not
   ready.
3. **Tag the risk.** Anything that can lock the reader out, destroy data or cost uptime gets
   its tag, and lockout-prone steps say how to keep a way back.
4. **Say what breaks.** A hardening setting with a known cost names the cost.
5. **Run it first.** State the distribution and version you tested on in the pull request.
6. **Plain words, short lines.** Lines are at most 100 characters. Escape `<`, `>` and `&`
   inside `<pre>`.

Markup used inside a page:

```html
<section id="anchor">
<h2>title</h2>
<h3>step <b class="t lock">lockout</b></h3>   <!-- tags: lock, wipe, down -->
<p>Why, in a sentence or two.</p>
<pre>command <var>placeholder</var>   <i># comment</i></pre>
<pre data-file="/etc/path">file contents</pre>
<pre class="w">runs on the workstation</pre>
<pre class="v">proves it worked</pre>
</section>
```

## What has been tested

Checked in containers on Debian 12 and 13 and Ubuntu 22.04 and 24.04, with a spot check of
the RHEL-family commands on Rocky Linux 9:

- **Loaded for real:** the sshd drop-in (`sshd -t`, `sshd -T`), the nftables ruleset and
  its variants, the firewall rollback timer (fire and disarm paths), sudoers files, the
  fail2ban jail, auditd rules, the rsyslog forwarder, apt auto-update settings, the netplan
  file, the sandboxed systemd unit, the backup service and its timer, `daemon.json` and the
  compose files.
- **Run for real:** ssh certificates and revocation, LUKS format and key-slot commands (on
  a file image), the partition-table copy, restic backup and restore, deletion refused by an
  append-only REST server, age, openssl, AIDE,
  and the diagnostic, audit and incident pipelines.

Not exercised, because a container cannot: anything that needs real hardware or a real
boot. That means boot parameters and the GRUB password, kernel lockdown, remote LUKS
unlock, mdadm and LVM, secure erase, BMC and IPMI, firmware, Secure Boot, TPM and
USBGuard. Reading a systemd credential back from inside a service also could not be tested
in Docker. Treat those sections with extra care and report what you find.

## Reporting a wrong or dangerous command

A mistake here can lock someone out of a server or erase a disk. If you find one, open an
issue with the page, the command, what it did and on which distribution. Fixes for these go
ahead of everything else.

## Disclaimer

This is a reference, not a substitute for knowing your own systems and threat model. Read
every command before you run it, and try it on a machine you can afford to lose.

## License

MIT. See `LICENSE`.
