# Studijní sešit – tabletová verze

Statický web (aplikace je celá v `index.html`), bez build kroku. Ikona na plochu: `manifest.webmanifest` a složka `ikony/`.

Nasazení: GitHub Pages z větve `main`, kořenová složka (soubor `.nojekyll` vypíná Jekyll). Funguje i na podcestě `/studijn-se-it/`, aplikace nepoužívá absolutní cesty.

## Synchronizace mezi zařízeními

Nepovinná, zapíná se v ⚙️. Data se ukládají do samostatného **soukromého** repozitáře uživatele (`studijni-sesit-data`) přes GitHub API; přístupový kód je uložený jen v zařízeních, v tomto repozitáři nejsou žádné klíče ani data. Soubor `pokrok.json` drží plány, série, XP a stav kartiček a otázek, složka `lekce/` obsah lekcí. Změny se slučují (popis u bloku „SYNCHRONIZACE“ v `index.html`).

## Učení

Chyby, radar, denní úkoly, záchrana série a poslech jsou popsané u bloku „PROCVIČOVÁNÍ CHYB, RADAR, DENNÍ ÚKOLY A ZÁCHRANA SÉRIE“ v `index.html`. Nově se ukládá jen `vs_daily` (synchronizuje se).

Odpovědi v záložkách Kartičky, Kvíz a Test se započítávají do opakování i do dnešního cíle plánu (`planCard()`, `planQ()`).

## Známky ze školy

Zapisují se do `vs_exams` (synchronizuje se). Označená témata, která nešla, se vrátí mezi chyby a lze pro ně založit opravný plán (`fix`, `opr` ve `vs_plans`). Popis u bloku „ZNÁMKY ZE ŠKOLY“ v `index.html`.

## Hlas a animace

Poslech čte jeden ze šesti hlasů Gemini (modely `gemini-3.8-flash-tts` a `gemini-3.8-flash-lite-tts`, u obou Google uvádí češtinu) nebo hlas zařízení. Nahrávky se ukládají do IndexedDB `vs_hlas` (nejvýš 250 MB, nejstarší se mažou) a nesynchronizují se. Bez klíče, při vyčerpaném limitu nebo chybě čte hlas zařízení. Animace vypíná `vs_anim` v ⚙️ a systémové omezení pohybu.

## Strukturní vzorce v kartičkách a otázkách

V textu kartičky nebo otázky stojí jako `<smiles>CCO</smiles>`, kreslí je `drawChem()` (SmilesDrawer). `smiMol()` kontroluje platnost zápisu a pozná stejnou látku v různém zápisu, takže v kvízu nejsou dvě správné možnosti. `addStruct()` vytváří kartičky a otázky z látek v přehledu lekce bez AI.
