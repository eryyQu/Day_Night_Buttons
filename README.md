# Day Night Buttons

Mod klienta dla **NeoForge 26.1.2**, który dodaje do ekranu ekwipunku dwa przyciski w lewym dolnym rogu:

- ☀ ustawia dzień (`/time set day`)
- ☾ ustawia noc (`/time set night`)

![Przyciski w ekwipunku](mods-image.png)

## Wymagania

- Minecraft **26.1.2**
- NeoForge **26.1.2.116** lub nowszy
- Uprawnienia do komendy `/time` (cheaty w świecie jednoosobowym lub OP na serwerze)

Mod działa tylko po stronie klienta, więc nie trzeba go instalować na serwerze.

## Instalacja

1. Pobierz plik `.jar` z zakładki **Releases**.
2. Wrzuć go do folderu `mods` w swojej instancji Minecrafta.
3. Uruchom grę i otwórz ekwipunek (klawisz `E`).

## Budowanie ze źródeł

Potrzebujesz **JDK 25**.

```
./gradlew build
```

Na Windowsie:

```
.\gradlew build
```

Gotowy plik znajdziesz w `build/libs/`.

## Licencja

Szczegóły w pliku `LICENSE`.