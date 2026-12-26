# Studijní sešit – tabletová verze

Statický web (jediný soubor `index.html`), bez build kroku.

Nasazení: GitHub Pages z větve `main`, kořenová složka (soubor `.nojekyll` vypíná Jekyll). Funguje i na podcestě `/studijn-se-it/`, aplikace nepoužívá absolutní cesty.

## Synchronizace mezi zařízeními

Nepovinná, zapíná se v ⚙️. Data se ukládají do samostatného **soukromého** repozitáře uživatele (`studijni-sesit-data`) přes GitHub API; přístupový kód je uložený jen v zařízeních, v tomto repozitáři nejsou žádné klíče ani data. Soubor `pokrok.json` drží plány, série, XP a stav kartiček a otázek, složka `lekce/` obsah lekcí. Změny se slučují (popis u bloku „SYNCHRONIZACE“ v `index.html`).

## Učení

Chyby, radar, denní úkoly, záchrana série a poslech jsou popsané u bloku „PROCVIČOVÁNÍ CHYB, RADAR, DENNÍ ÚKOLY A ZÁCHRANA SÉRIE“ v `index.html`. Nově se ukládá jen `vs_daily` (synchronizuje se). Poslech čte hlas zařízení, nepoužívá AI.
