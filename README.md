<p align="center"><img src="nahledy/ikona.png" width="82" alt=""></p>
<h1 align="center">Sosáč Player</h1>
<p align="center">
  Neoficiální přehrávač pro Sosáč a Streamuj.tv na počítači, telefonu i televizi.<br>
  Začněte sledovat na telefonu a pokračujte na TV od stejného místa.
</p>
<p align="center">
  <a href="https://github.com/Hradlo/SosacPlayer-Public/releases/latest"><strong>Stáhnout nejnovější verzi</strong></a>
  &nbsp; · &nbsp; <a href="#linux">Spuštění na Linuxu</a>
  &nbsp; · &nbsp; <a href="#samsung-smart-tv">Instalace na Samsung TV</a>
  &nbsp; · &nbsp; <a href="https://github.com/Hradlo/SosacPlayer-Public/issues">Nahlásit problém</a>
</p>

![Domovská obrazovka s filmovým tipem a vlastním seznamem na televizi](nahledy/tv.jpg)

## Stažení

Přehrávač je zdarma. Potřebujete internet a vlastní účty [Sosáč](https://tv.sosac.tv/cs/registration) a [Streamuj.tv](https://www.streamuj.tv/signup). Přehrávání celých videí závisí na vašem přístupu ke službě Streamuj.tv. Aplikace neobsahuje filmy, seriály ani předplatné.

| Zařízení | Požadavky | Nejnovější verze |
| --- | --- | --- |
| Windows | Windows 10 nebo 11, x64 | [Instalátor EXE](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Setup.exe) |
| Mac | macOS 13 nebo novější, Apple Silicon | [Aplikace ZIP](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Mac-arm64.zip) |
| Linux | x86‑64 (Intel nebo AMD) | [AppImage](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Linux-x86_64.AppImage) · [Návod](#linux) |
| Telefon a tablet | Android 8+, aktuální WebView | [Mobilní APK](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer.apk) |
| Android TV a Google TV | Android 8+, aktuální WebView | [Televizní APK](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-TV.apk) |
| Samsung Smart TV | Tizen 4.0 a vyšší | [WGT](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Tizen.wgt) · [ZIP](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Tizen.zip) |

Na Macu rozbalte ZIP a přesuňte **Sosac Player** do Aplikací. Na Androidu otevřete odpovídající APK a potvrďte instalaci. Windows může upozornit na neznámého vydavatele. Aplikace pro Mac má místní podpis bez notarizace, Windows EXE nemá podpis Authenticode. Kontrolní součty SHA-256 najdete u [vydání](https://github.com/Hradlo/SosacPlayer-Public/releases/latest).

## Linux

Stáhněte soubor **AppImage**. Ve vlastnostech souboru povolte spuštění jako programu a otevřete ho dvojklikem. Případně ve složce se staženým souborem spusťte:

```sh
chmod +x SosacPlayer-Linux-x86_64.AppImage
./SosacPlayer-Linux-x86_64.AppImage
```

Na Ubuntu 24.04 jsme automaticky ověřili spuštění aplikace, kontrolu aktualizací a přehrání testovacího videa H.264. Pokud narazíte na problém, do [hlášení](https://github.com/Hradlo/SosacPlayer-Public/issues) přidejte název a verzi distribuce a případnou chybovou zprávu.

## Samsung Smart TV

1. Do počítače stáhněte [Sosáč TV Installer pro Windows nebo Mac](https://github.com/Hradlo/SosacTVInstaller-Public#readme) a přehrávač jako [WGT](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Tizen.wgt) nebo [ZIP](https://github.com/Hradlo/SosacPlayer-Public/releases/latest/download/SosacPlayer-Tizen.zip). Stačí jeden soubor. Oba mají stejný obsah i kontrolní součet a jsou nepodepsané. **Nerozbalujte je.**
2. Připojte počítač a TV ke stejné síti. V nabídce **Aplikace** na TV zadejte `12345`, zapněte **Developer Mode**, zadejte IP adresu počítače a restartujte TV.
3. V instalátoru vyhledejte TV, vyberte stažený WGT nebo ZIP a zvolte **Podepsat a nainstalovat**. Při první instalaci se v prohlížeči přihlaste k Samsung Developers. Instalátor balíček podepíše pro vaši TV.
4. Pro další aktualizace zachovejte stejný počítač a podpisový profil. [Podrobný postup a řešení potíží](https://github.com/Hradlo/SosacTVInstaller-Public#instalace-a-aktualizace).

Přehrávač jsme vyzkoušeli na Tizenu **4.0, 5.5, 6.0 a 9.0**.

## Co přehrávač umí

<img src="nahledy/telefon.jpg" align="right" width="180" alt="Domovská stránka na telefonu">

- **Vyhledávání:** stačí vybrat rok nebo rozmezí let, žánr a jazyk. Název můžete nechat prázdný. Na TV vyberte „Hledat / filtry“.
- **Můj seznam:** oblíbené filmy a seriály najdete na jednom místě.
- **Pokračování ve sledování:** pozice a oblíbené se synchronizují přes účet Sosáč. Zhlédnuté díly poznáte podle zelené fajfky.
- **Přehrávač Kino:** časová osa, předpokládaný čas konce a tlačítko Další díl vpravo nahoře. Zvuk, titulky a kvalitu vyberete na spodní liště. Na počítači a telefonu můžete při stahování videa zvolit kvalitu.
- **Ovládání na TV:** OK pozastaví nebo spustí video. Šipkami vlevo a vpravo se posunete o 30 sekund. Šipkou nahoru otevřete lištu ovládání, dolů časovou osu. Z časové osy se šipkou nahoru dostanete na další díl, pokud je dostupný.
- **Nastavení přehrávání:** volby Preferovaný jazyk a Preferovaná kvalita určují, co se má při spuštění vybrat, pokud je daná možnost dostupná.
- **Česká klávesnice na TV:** písmena s diakritikou najdete nad čísly. V Nastavení můžete místo této řady zapnout volbu **Diakritika podržením OK**.

<br clear="right">

| Detail filmu | Přehled dílů seriálu |
| --- | --- |
| ![Detail filmu](nahledy/film.jpg) | ![Detail seriálu](nahledy/serial.jpg) |

<details>
<summary>Domovská obrazovka na počítači</summary>

![Přehrávač na počítači](nahledy/domu.jpg)

</details>

## Aktualizace a soukromí

Veřejná verze kontroluje nová vydání přímo na GitHubu, bez aktivačních kódů. Kontrolu můžete spustit také v **Nastavení**. Počítač a Android před instalací ověřují digitální podpis údajů o aktualizaci a kontrolní součet souboru. Na Macu a Linuxu po stažení ukončete přehrávač a nahraďte původní aplikaci rozbalenou verzí pro Mac nebo novým souborem AppImage pro Linux. Samsung zobrazí dostupnou verzi, instalaci provedete z počítače.

Katalog a přehrávání zajišťují externí služby. Přihlašovací údaje k těmto službám neposílejte do hlášení problémů. Na sdíleném zařízení se po použití odhlaste, zejména na TV, kde se přístup ukládá do místního úložiště aplikace.

Jde o nezávislý projekt. Používejte jej pouze pro obsah, ke kterému máte oprávněný přístup. Tento repozitář slouží k distribuci přehrávače a k hlášení problémů. [Zdrojový kód instalátoru pro Samsung TV](https://github.com/Hradlo/SosacTVInstaller-Public) je dostupný samostatně.
