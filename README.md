# Wirtualna Szkoła – Matematyka

Nowe wydanie klasycznej gry edukacyjnej **„Wirtualna Szkoła – Matematyka”** (YDP, 1998), które działa
na współczesnych komputerach z **Windows** i **Linuksem**. Bez emulatorów, bez Wine i bez
instalowania starego systemu. Wystarczy płyta z grą.

<p align="center">
  <img src="docs/screenshots/miasto.png" width="45%" alt="Przylot do miasta">
  <img src="docs/screenshots/zadanie.png" width="45%" alt="Zadanie w grze">
</p>
<p align="center">
  <img src="docs/screenshots/statek.png" width="45%" alt="Planeta widziana ze statku">
  <img src="docs/screenshots/notatnik.png" width="45%" alt="Notatnik z encyklopedią">
</p>

## Czego potrzebujesz

- **Własnej płyty „Wirtualna Szkoła – Matematyka”**: jako obraz `.iso` albo jako katalog ze
  skopiowaną zawartością płyty. Ten program **nie zawiera** grafik, dźwięków ani zadań z gry.
  Należą one do ich właścicieli.
- Komputera z Windows albo Linuksem (64-bit).

## Pobieranie

Gotowe paczki znajdziesz w zakładce
[**Releases → latest**](https://github.com/szymor/wirtualna-szkola-matematyka-re/releases/tag/latest):

- **Windows:** `wsm-…-windows-x86_64.zip`
- **Linux:** `wsm-…-linux-x86_64.tar.gz`

Rozpakuj paczkę w dowolnym miejscu. Nie trzeba niczego instalować.

## Uruchamianie

Najprościej: **skopiuj plik `.iso` z grą do katalogu z programem** i uruchom go.

- **Windows:** kliknij dwukrotnie `wsm.exe` (albo przeciągnij plik `.iso` na `wsm.exe`).
- **Linux:** uruchom `./wsm`.

Jeśli obok programu nie ma obrazu płyty, program zapyta o niego w zwykłym okienku wyboru pliku
i zapamięta Twój wybór na następny raz.

Możesz też wskazać płytę ręcznie, w wierszu poleceń:

```
wsm YDP_WS_MAT.iso
wsm ścieżka/do/katalogu-z-płytą
```

**Linux, skrót w menu:** polecenie `./install-desktop-entry.sh` dodaje grę (z ikoną) do menu
aplikacji. Po przeniesieniu katalogu uruchom je ponownie, a `--remove` usuwa skrót.

## Sterowanie

| Klawisz | Działanie |
|---|---|
| **F11** lub **Alt+Enter** | okno / pełny ekran |
| **F10** | zmiana sposobu powiększania obrazu (wybór jest zapamiętywany) |

Gra ma oryginalną rozdzielczość 640×480, więc na dużym ekranie obraz jest powiększany.
Klawisz F10 przełącza między trybami:

- **pixelart** (domyślny): równe i prawie ostre piksele,
- **nearest**: ostre, ale piksele mogą mieć różne rozmiary,
- **linear**: gładko, ale nieco rozmyte,
- **integer**: ostre i równe, za to z szerszą czarną ramką.

Opcje przy uruchamianiu: `--fullscreen` (start od razu na pełnym ekranie) i `--scale TRYB`
(jeden z powyższych trybów).

## Zapisane postępy i dyplomy

Gra sama zapisuje postępy przy wyjściu. Wydrukowane dyplomy trafiają do plików PNG. Wszystko
znajdziesz w katalogu:

- **Windows:** `%APPDATA%\YDP\WSMatem\`
- **Linux:** `~/.local/share/YDP/WSMatem/`

## Częste pytania

**Czy mogę pobrać tu samą grę?**
Nie. To tylko „odtwarzacz”, który zastępuje stary program z płyty. Treść gry pochodzi z Twojej
płyty.

**Jak zrobić obraz `.iso` z płyty?**
Na Linuksie wystarczy np. `dd if=/dev/cdrom of=YDP_WS_MAT.iso`. Na Windows użyj dowolnego
programu do tworzenia obrazów płyt. Możesz też po prostu skopiować całą zawartość płyty do
katalogu i wskazać ten katalog.

**Napisy w polach tekstowych wyglądają nieco inaczej niż kiedyś.**
Program używa czcionek Arial i Times New Roman, jeśli znajdzie je w systemie. Jeśli ich nie ma,
korzysta z dołączonych, bardzo podobnych czcionek Liberation.

## Licencja

Program jest wolnym oprogramowaniem na licencji **GNU GPL w wersji 3 lub nowszej**
(zobacz [COPYING](COPYING)). „Wirtualna Szkoła – Matematyka” oraz cała zawartość płyty są
własnością ich autorów i wydawcy (YDP). Ten projekt nie jest z nimi związany.
