# Lock It Down for Windows

**A free Windows app that looks for common weak spots on your PC and your home internet, and tells you in plain words what to do about them.**

### [⬇ Download the latest version](https://github.com/mikeiem/Lock-It-Down-PC/releases/latest)

Pick the file **Lock-It-Down.exe**. (The small file that ends in .sig is for the app itself; you don't need it.)

Have a Mac? There is a [Mac version](https://github.com/mikeiem/Lock-It-Down-Mac) too. On a phone or tablet, use the [web page](https://mikeiem.github.io/Lock-It-Down/).

## What you need

- Windows 11, or Windows 10 (version 1809 or newer), 64-bit.
- Nothing else: it's one file, and there is nothing to set up.

## Start it

1. Move the downloaded file to a folder where it can stay, such as Documents.
2. Double-click it.
3. Windows shows a blue window: **"Windows protected your PC"**. Press **More info**, then **Run anyway**. You see this once.

**Why the blue window?** Windows shows it for programs from makers it doesn't know. Knowing a maker takes a paid certificate, and this app doesn't have one yet. It doesn't mean that a virus was found, and it doesn't prove that a file is fine either. So download the app only from this page. To be sure you have the right file, compare its fingerprint (SHA-256) with the one on the download page. In PowerShell:

```powershell
Get-FileHash "Lock-It-Down.exe"
```

The app doesn't ask for administrator rights to run. To remove it, close it, turn off "Start this app when I sign in to Windows" in its settings if you turned that on, and delete the file. Its history is in the folder `%LOCALAPPDATA%\NetworkTester`; you can delete that too.

## What it does

- **Do this next:** one step at a time, the biggest risk first.
- **Your PC:** checks its own protection, such as Microsoft Defender, the firewall, disk encryption, updates and backups, and shows what starts with Windows.
- **Your home internet:** looks for doors open to strangers, tells you if your router is one that criminals go after or if something at home may be infected, tests your speed, and records when the internet drops and where it broke.
- **Your network:** shows the devices on your network and tells you when a new one joins.
- **Is this a scam?** Answer a few questions about a strange call, message or offer, and get a plain answer.
- **Scammed or hacked?** What to do in the first hour, in order.
- **Your accounts:** steps to freeze your credit and to claim your Social Security, E-Verify and IRS accounts before a criminal does.

There is a **Basic** view for everyone and an **Advanced** view for people who want all the details.

## Your privacy

- No account, no ads, and nothing about how you use the app is collected.
- Your history, ticks and settings stay on your PC.
- To do its checks, the app asks a few outside services, such as Cloudflare, Google, Shodan, GreyNoise and Spamhaus. They see your internet address, as every website does. The app lists all of them and what each one is asked: **Settings → IS THIS SAFE TO RUN?**
- A speed test runs when the app starts and once a day, not while you are visiting someone, and can use up to 2 GB on a very fast line. It skips connections that Windows calls metered. **You can turn it off in Settings**; do that if your internet has a data limit.

## New versions

The app looks here when it starts and once a day, and tells you when there is a new version. Press **INSTALL AND RESTART**: it takes about a minute, and your history and settings stay. It never installs anything by itself.

Before it installs, the app checks that the new version was signed with its maker's own key. If a new version doesn't start on your PC, the old one comes back by itself.

**Do you have version 1.0.0 or 1.0.1?** Those can't do this yet. Download the new file once and use it instead of the old one.

## Found a problem, or have an idea?

[Tell us here](https://github.com/mikeiem/Lock-It-Down-PC/issues/new/choose). You need a free GitHub account.

> **Everybody can read what you post.** Leave out passwords, internet addresses, and the names of your devices and Wi-Fi. Look at a screenshot closely before you add it: the app shows all of these.

## Good to know

No app can find everything or promise that you're safe. Lock It Down gives general information, not professional advice. It is provided "as is", without any warranty, and you use it at your own risk. It isn't connected with the companies it names. The full text is in the app: **Settings → MORE SETTINGS → GOOD TO KNOW**.
