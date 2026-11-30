# HOME WATER CONTROLLER · Vzdálený přístup

Výchozí stav projektu k 30. 11. 2026. Cílem je otevřít z telefonu mimo domov stávající web obou ESP32 přes soukromou VPN a dál používat jejich místní adresy a přihlášení.

## Zvolená cesta pro domácí síť

Domácí přípojka funguje bez veřejné IP a administrace Archeru AX12 je dostupná. Pro první nasazení počítáme s [Home Assistant Green](#home-assistant-green) a Tailscale Personal. Rozpočet zahrnuje jednorázovou cenu centrály a běžný provoz elektřiny a stávajícího připojení. Pro tento postup stačí bezplatný tarif Tailscale Personal bez předplatného Home Assistant Cloud. Zkouška může začít jednou deskou.

V Archeru otevři **Advanced → Network → DHCP Server → Address Reservation → Add**. Pokud je v okně tlačítko **View Connected Devices**, vyber přímo ESP32 ze seznamu. Rezervuj její současnou použitelnou adresu. U desky na kabelu vyber připojení W5500, u desky na Wi-Fi její Wi-Fi připojení. Po obnovení tohoto připojení ověř adresu a místní web. Pokud DHCP poskytuje jiný router, rezervaci nastav na něm.

[Návod k rezervaci adres na TP-Linku](https://www.tp-link.com/us/support/faq/182/)

## Home Assistant Green

1. Zapoj Green do zásuvky a dodaným síťovým kabelem do Archeru. Na telefonu v domácí Wi-Fi otevři aplikaci Home Assistant nebo místní stránku `http://homeassistant.local:8123`. Pokud název nefunguje, použij adresu Green z přehledu připojených zařízení na routeru.
2. V Home Assistantu vytvoř svůj účet a v uživatelském profilu si zvol češtinu. Nainstaluj a spusť komunitní aplikaci **Tailscale**. Tlačítko **Open Web UI** znamená **Otevřít webové rozhraní** a spustí přihlášení do Tailscale.
3. V konfiguraci doplň u **Advertise routes** jen skutečné místní adresy desek, každou s příponou `/32`. Změnu ulož a aplikaci restartuj. Trasy potom schval v přehledu zařízení Tailscale a povol svému účtu přístup k webovému portu ESP32. Telefon připoj ke stejnému účtu Tailscale.
4. Vypni v telefonu Wi-Fi, zapni mobilní data a ověř, že přes Tailscale otevřeš stávající místní adresu první ESP32. Až bude druhá připravená, přidej její adresu a zopakuj zkoušku.

[Home Assistant Green · připojení](https://www.home-assistant.io/installation/green/) · [Instalace komunitní aplikace Tailscale](https://github.com/hassio-addons/app-tailscale/blob/main/tailscale/DOCS.md#installation) · [Osobní tarif Tailscale](https://tailscale.com/pricing)

## Další zařízení

Pro FVE počítáme se stejnou domácí centrálou. Konkrétní připojení vybereme podle rozhraní střídače. U kurníku nejprve prověříme dosah domácí sítě. Pokud bude venku na stejném pozemku, může pomoci venkovní bezdrátový spoj nebo kabel. Datovou SIM posoudíme, až pokud domácí síť nebude použitelná. Místní řízení vody a kurníku zůstává na příslušných zařízeních.

## Výchozí sestava

| Položka | Soubor |
| --- | --- |
| Zdrojový kód ESP32 #1 | [ESP32_1.ino](firmware/ESP32_1/ESP32_1.ino) |
| Zdrojový kód ESP32 #2 | [ESP32_2.ino](firmware/ESP32_2/ESP32_2.ino) |
| OTA ESP32 #1 | [REV112 pro ESP32 #1](ota/ESP32_1_REV112_CORE3_BENCH.bin) |
| OTA ESP32 #2 | [REV112 pro ESP32 #2](ota/ESP32_2_REV112_CORE3_BENCH.bin) |
| Poslední pomocník Windows 7 | [Čtení hesla přes USB s výpisem průběhu](tools/HWC_REV112_obnova_hesla_Win7_vypis_USB.zip) |
| První nahrání přes USB na Windows 7 | [Postup REV97 a OTA](docs/REV103_BASE_AND_OTA.md) |

Výchozí firmware je z commitu `bf1b47f`. Poslední pomocník je z commitu `b755b2f`. Pomocník je samostatný soubor pro počítač. Pro běžné používání VPN se do ESP32 nic nepřehrává. Obě jednotky dál samostatně zajišťují místní řízení přes Wi‑Fi nebo Ethernet. Stávající web používá účet `admin` a vlastní heslo každé desky.

## Varianta A · WireGuard na domácím TP-Linku

Pro Archer AX12(EU) V1 je server WireGuard dostupný od firmwaru 1.1.28 Build 20250523. Tahle varianta vyžaduje přístup do administrace, režim Router a z internetu dosažitelný WAN přívod. Při veřejné dynamické IPv4 použij DDNS, pokud je k dispozici. Jestli je před Archerem vlastní router nebo modem v režimu routeru, musí být přístup k UDP portu VPN zajištěný i tam. Pokud je přívod za CGNAT bez dosažitelné veřejné adresy, použij variantu B.

1. Doma si ověř místní IP každé desky a otevři oba weby. Pokud máš správu routeru, rezervuj tyto adresy v DHCP pro skutečně používaná síťová rozhraní.
2. V TP-Linku otevři **Advanced → VPN Server → WireGuard**. Zapni server a zvol **Home Network Only**. Vytvoř profil pro telefon a importuj ho do aplikace WireGuard. QR kód ani export profilu nikomu neposílej.
3. Vypni v telefonu domácí Wi‑Fi, zapni mobilní data a spojení WireGuard. Otevři místní adresu každé ESP32 ve webovém prohlížeči a přihlas se účtem `admin`.

[Podpora Archer AX12 V1](https://www.tp-link.com/cz/support/download/archer-ax12/v1/#Firmware) · [Návod TP-Link k WireGuardu](https://www.tp-link.com/us/support/faq/3772/) · [Dosažitelnost domácí VPN z internetu](https://www.tp-link.com/uk-ua/support/faq/4653/)

## Varianta B · Tailscale na domácí bráně

Pokud místo Green použiješ stále zapnuté Raspberry Pi nebo jiný podporovaný Linux, připoj ho ke stejné domácí síti. Brána musí otevřít místní web obou ESP32. Tailscale funguje i v běžné síti za CGNAT a standardně se obejde bez příchozího přesměrování portu. Pro Arduino a pomocníka může dál sloužit Windows 7.

1. Přihlas domácí bránu a telefon do vlastní sítě Tailscale. Na Linuxu podle návodu zapni směrování IPv4. Ohlas jen adresy ESP32 jako jednotlivé trasy `/32`. Pokud zkoušíš jen jednu jednotku, použij jednu trasu. Doplň jejich skutečné místní adresy. Po přihlášení brány můžeš použít příkaz v následujícím příkladu.
2. Schval obě trasy v administraci Tailscale. Přístupové pravidlo pro obě adresy nastav svému účtu na `tcp:80`. V existující síti přitom zkontroluj širší pravidla, která by tyto adresy už zpřístupňovala. Po změně místní IP uprav i příslušnou trasu.
3. Na telefonu vypni Wi‑Fi, připoj Tailscale a otevři stejnou místní adresu každé ESP32 jako doma. Pro běžný přístup přes domácí síť VPN na telefonu vypni nebo nech odpojenou.

Příklad pro dvě zařízení. Nahraď obě ukázkové IP adresy skutečnými adresami svých ESP32.

```sh
sudo tailscale set --advertise-routes=192.168.1.20/32,192.168.1.21/32
```

[Tailscale · Nastavení brány pro místní zařízení](https://tailscale.com/docs/features/subnet-routers/how-to/setup) · [Tailscale · Přístupová pravidla](https://tailscale.com/docs/reference/syntax/grants) · [Tailscale · Požadavky na Windows](https://tailscale.com/docs/install/windows)

## Ověření po nasazení

- Přes mobilní data a zapnutou VPN se zobrazí přihlašovací okno a stavová stránka každé připojené ESP32.
- Po vypnutí VPN na mobilních datech místní web dostupný není. Webový port HTTP na routeru zůstává zavřený pro veřejný internet.
- Při vypnuté VPN na telefonu doma zůstává místní web dostupný. Ochrany čerpadel pracují místně i bez přístupu z internetu.
- Na GitHub patří výchozí soubory projektu. Hesla a privátní profily VPN zůstanou u uživatele.

Stav vydání. Výchozí REV112 je připravená, místní web ESP32 #1 už byl vyzkoušený. Zapnutí Tailscale a ověření přes mobilní data čeká na domácí centrálu.
