<p align="center"><img src="icon.png" width="128" alt="Dormant"></p>

<h1 align="center">Dormant</h1>

<p align="center"><b>Free up disk space. Keep every project one click away.</b><br>
<b>Uvolní místo na disku. Každý projekt na jedno kliknutí.</b></p>

<p align="center">
  <a href="https://github.com/NexusSync-Systems/dormant-releases/releases/latest/download/Dormant.dmg"><b>Download Dormant.dmg</b></a>
  · macOS 14 Sonoma or later · signed and notarized<br>
  <a href="https://github.com/NexusSync-Systems/dormant-releases/releases/latest/download/Dormant.dmg"><b>Stáhnout Dormant.dmg</b></a>
  · macOS 14 a novější · podepsané a notarizované
</p>

<p align="center"><img src="menu.png" width="406" alt="Dormant menu: projects sleeping soon, asleep and active, 7.4 GB freed"></p>

[Website](https://nexusstack.eu/en/dormant) · [Web česky](https://nexusstack.eu/dormant) · [Source code (MIT) / Zdrojový kód](https://github.com/NexusSync-Systems/dormant) · [English](#english) · [Česky](#česky)

---

## English

Dormant puts inactive Git projects to sleep: it frees their disk space, keeps your secrets
and local files safe, and restores everything exactly where it was with a single click.

- **Sleep**: projects you haven't touched for a while leave the disk. The folder stays as a
  placeholder; `.env` files, keys and other local files that aren't on GitHub go to a vault.
- **Wake**: one click (or a double-click in Finder) brings the project back to the same place,
  local files included.
- **Safe by default**: Dormant won't put a project to sleep while anything exists only on your Mac.
  It can push missing commits or save uncommitted work to a backup branch for you — only after you
  confirm, never with `--force`, and never if it finds a secret or a file over 50 MB.
- **GitHub accounts**: personal, work and organization accounts, GitHub Enterprise Server,
  organizations with SSO. Create a repo for a project that has none, or download repos you don't
  have on disk yet.
- **Menu bar app** with a daily background check and notifications before anything goes to sleep.
- **“Where I left off” summary** (optional): a local model through [Ollama](https://ollama.com) writes a short note when a project goes to sleep and shows it when it wakes up. Your code never leaves the Mac.

Dormant speaks English and Czech, following your Mac's preferred languages.

### Install

Download [`Dormant.dmg`](https://github.com/NexusSync-Systems/dormant-releases/releases/latest/download/Dormant.dmg),
open it and drag Dormant to Applications. On first launch it offers to install the `dormant`
command and the daily check.

From 1.4.0 on, Dormant updates itself: it checks for a new version once a day and installs it
after you confirm (Settings → General). Updates are signed; coming from 1.3.0, update manually once.

### Privacy

Dormant has no server and collects no data. You sign in to GitHub on github.com (device flow);
the token is stored only in your Mac's Keychain. The daily update check downloads the version list
from this repository and sends nothing about you or your projects. Dormant sees only the repositories your own
account can access and talks only to GitHub. You can revoke access any time at
[github.com/settings/applications](https://github.com/settings/applications).
Full privacy policy (Czech): [nexusstack.eu/aplikace/dormant/ochrana-udaju](https://nexusstack.eu/aplikace/dormant/ochrana-udaju).

---

## Česky

Dormant uspává neaktivní projekty z GitHubu: uvolní místo na disku, schová tajemství a lokální
soubory do trezoru a jedním kliknutím vrátí všechno přesně na místo.

- **Uspání**: projekty, na kterých se dlouho nepracovalo, zmizí z disku. Složka zůstane jako
  rezervace; `.env`, klíče a další lokální soubory, které nejsou na GitHubu, jdou do trezoru.
- **Probuzení**: jedno kliknutí (nebo dvojklik ve Finderu) vrátí projekt na stejné místo
  i s lokálními soubory.
- **Bezpečně**: Dormant neuspí projekt, dokud je něco jen na tvém Macu. Chybějící commity umí
  pushnout a rozdělanou práci uložit do záložní větve — jen po tvém potvrzení, nikdy s `--force`
  a nikdy, když najde tajemství nebo soubor nad 50 MB.
- **GitHub účty**: osobní, pracovní i organizace, GitHub Enterprise Server, organizace se SSO.
  Projektu bez GitHubu založí repo, repozitáře, které na disku nemáš, stáhne.
- **Aplikace v liště** s denní kontrolou a upozorněním, než něco usne.
- **Shrnutí „kde jsem skončil“** (volitelné): lokální model přes [Ollamu](https://ollama.com) při uspání napíše krátkou poznámku a po probuzení ji ukáže. Kód neopustí Mac.

Dormant mluví česky i anglicky podle preferovaných jazyků Macu.

### Instalace

Stáhni [`Dormant.dmg`](https://github.com/NexusSync-Systems/dormant-releases/releases/latest/download/Dormant.dmg),
otevři ho a přetáhni Dormant do Aplikací. Při prvním spuštění nabídne instalaci příkazu
`dormant` a denní kontroly.

Od verze 1.4.0 se Dormant aktualizuje sám: jednou denně zkontroluje, jestli nevyšla nová verze,
a nainstaluje ji po potvrzení (Nastavení → Obecné). Aktualizace jsou podepsané; z 1.3.0 je
potřeba jednou aktualizovat ručně.

### Soukromí

Dormant nemá žádný server a nic nesbírá. Ke GitHubu se přihlašuješ na github.com (Device Flow),
token je jen v Klíčence tvého Macu. Denní kontrola aktualizací stáhne seznam verzí z tohoto
repozitáře a nic o tobě ani o projektech neposílá. Dormant vidí jen repozitáře, ke kterým má přístup tvůj vlastní
účet, a mluví jen s GitHubem. Přístup kdykoli zrušíš na
[github.com/settings/applications](https://github.com/settings/applications).
Celé zásady: [nexusstack.eu/aplikace/dormant/ochrana-udaju](https://nexusstack.eu/aplikace/dormant/ochrana-udaju).
Stránka aplikace: [nexusstack.eu/dormant](https://nexusstack.eu/dormant).

---

This repository contains releases only. Tento repozitář obsahuje jen vydání.
© NexusSync Systems s.r.o.
