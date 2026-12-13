<div align="center">

<img src="assets/hero.svg" alt="NazZ — cybersecurity and reverse engineering" width="100%"/>

<img src="https://komarev.com/ghpvc/?username=nezaazl&label=visitors&color=22d3ee&style=flat-square" alt="visitors"/>
<img src="https://img.shields.io/badge/focus-reverse%20engineering-a78bfa?style=flat-square" alt="focus"/>
<img src="https://img.shields.io/badge/status-learning%20in%20public-f472b6?style=flat-square" alt="status"/>

</div>

---

### `whoami`

```yaml
name:     NazZ
role:     security learner · reverse engineering
mode:     60 days · 3 hours a day · notes in Obsidian
scope:    own VMs, THM, HTB, PortSwigger, crackmes, CTF
rule:     сначала «почему работает», потом инструмент
```

Я не коллекционирую эксплойты. Мне интересно, **почему** программа делает то, что делает:
как байты становятся процессом, как данные становятся кодом, как защита меняет план атаки.

Всё, что я учу, превращается в заметки, схемы и свои мини-инструменты — потому что
объяснить механизм сложнее, чем повторить команду.

---

### `./now`

**Учусь**

- реверс-инжиниринг: asm → PE → x64dbg / Ghidra
- сети: TCP/IP, DNS, TLS, разбор трафика
- веб: OWASP Top 10 на PortSwigger Academy
- Windows internals: процессы, токены, Sysinternals

**Строю**

- личное хранилище знаний на 60 дней курса
- свои утилиты: баннер-граббер, сканер, PE-триаж
- writeups, которые понятны другому человеку

---

### `./toolbox`

<div align="center">

**Система и сети**

<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows"/>
<img src="https://img.shields.io/badge/WSL2-4D4D4D?style=for-the-badge&logo=linux&logoColor=white" alt="WSL2"/>
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>

**Разведка и веб**

<img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
<img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>

**Реверс и память**

<img src="https://img.shields.io/badge/x64dbg-1F6FEB?style=for-the-badge&logo=bugatti&logoColor=white" alt="x64dbg"/>
<img src="https://img.shields.io/badge/Ghidra-FF6A00?style=for-the-badge&logo=nsa&logoColor=white" alt="Ghidra"/>
<img src="https://img.shields.io/badge/IDA%20Free-FF4D4D?style=for-the-badge&logo=hexrays&logoColor=white" alt="IDA Free"/>
<img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET"/>
<img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C/C++"/>

**Код и заметки**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" alt="Obsidian"/>
<img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown"/>

</div>

---

### `./roadmap`

<img src="assets/roadmap.svg" alt="60-day roadmap" width="100%"/>

| Недели | Блок | Что внутри |
| :---: | --- | --- |
| 0 | Старт | WSL2, изоляция, Python, Obsidian, git |
| 1–2 | Фундамент | CLI, TCP/IP, DNS, HTTP/TLS, порты, Python-сети |
| 3–4 | Разведка и веб | nmap, Wireshark, OWASP, Burp, SQLi, XSS, SSRF, JWT |
| 5–7 | Реверс-инжиниринг | asm, PE, стек, x64dbg, Ghidra, IDA, dnSpyEx, Cheat Engine |
| 8 | Эксплуатация | buffer overflow, ROP, ASLR/DEP/canary, Metasploit |
| 9–10 | «Знают единицы» | Windows internals, AD, Volatility, детект, финальный CTF |

---

### `./build`

**60-дневный vault** — личная база знаний по курсу: не список ссылок, а система.

- 10 недель, 60 дней, 3 часа в день
- 7 карт тем (MOC) и 5 шаблонов заметок
- режим наставника: задача → подсказки по уровням → разбор
- карта слабых мест с баллами и доказательствами
- линк-чекер: 166 ссылок, 0 битых

```text
W0  ██████████  старт: среда, изоляция, git
W1  ░░░░░░░░░░  CLI и сети
W2  ░░░░░░░░░░  TCP/IP, DNS, Python
W3  ░░░░░░░░░░  nmap, Wireshark, OSINT
W4  ░░░░░░░░░░  OWASP, Burp
W5  ░░░░░░░░░░  asm, PE, x64dbg
W6  ░░░░░░░░░░  Ghidra, IDA
W7  ░░░░░░░░░░  .NET, память, эксплуатация
W8  ░░░░░░░░░░  ROP, Metasploit, Windows
W9  ░░░░░░░░░░  AD, форензика, финальный CTF
```

`1 / 10` · обновляется по мере прохождения

---

### `./principles`

```diff
+ понять механизм, потом нажимать кнопки
+ легальные среды: свои VM, лабы, CTF, bug bounty в scope
+ каждая ошибка — записанный урок, иначе она вернётся
- чужой сайт без разрешения
- «кряки» и сборки инструментов от неизвестных
- эксплойт без понимания, почему он сработал
```

---

<div align="center">

**`learning in public`** · заметки, лабы и разборы — в приватном vault, всё легальное

<a href="https://github.com/nezaazl?tab=repositories">
  <img src="https://img.shields.io/badge/repositories-18181B?style=for-the-badge&logo=github&logoColor=white" alt="repositories"/>
</a>

</div>

<img src="assets/outro.svg" width="100%" alt="learning in public"/>
