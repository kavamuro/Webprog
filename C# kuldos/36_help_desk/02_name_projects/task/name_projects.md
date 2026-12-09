# Projektnevek és felelősségek

## Feladat

Az MVP (`doc/agilis/MVP.md`) és a szerepkörtáblázat alapján mutasd be az alkalmazás projektjeit Markdown-táblázatban vagy draw.io-diagramon. Válassz az alkalmazáshoz illő közös névelőtagot, és adj egyedi nevet a két kliensnek, a közös backendnek és a két megosztott projektnek. A megosztott projektek egyike a kliensek közös kódjához tartozik, a másikat a kliensek és a backend is használhatják.

Minden projekthez add meg röviden a felelősségét. A két kliensnél nevezd meg a hozzá tartozó szerepkört. A projektlista legyen elérhető a `doc/` mappából egy Markdown-dokumentumban. Ha diagramot választasz, a szerkeszthető `.drawio` fájlt is add le, és az exportált képet relatív útvonallal ágyazd be a Markdown-dokumentumba.

Ajánlott leadási hely és fájlnév: `doc/design/02_project_names.md`. Diagram esetén az ajánlott forrásfájl `doc/design/02_project_names.drawio`. Az exportált kép is kerülhet mellé.

## Példa egy könyvtári alkalmazáshoz

| Projektnév | Felelősség |
| --- | --- |
| `LibraryApp.Reader.Wpf` | Az olvasó elküldi a kérelmét és követi az állapotát. |
| `LibraryApp.Librarian.Wpf` | A könyvtáros elbírálja a kérelmeket és kezeli az olvasóköröket. |
| `LibraryApp.WebApi` | Kiszolgálja a két kliens kéréseit. |
| `LibraryApp.Client.Shared` | A kliensek közös kódja, például ViewModelek és szolgáltatások. |
| `LibraryApp.Shared` | A backend és a kliensek közös adatmodelljei, például API-válasz DTO-k. |

[User story](../user_story/name_projects.md) · [DoD és pontozás](name_projects_rubric.md)
