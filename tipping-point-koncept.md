# TIPPING POINT — koncept

Instantní browserová arkáda pro hub Nevixo (playnevixo.com). Interní prototyp,
zatím **není** v poli `GAMES` na homepage. Provizorní 3D grafika (Three.js) hotová.
Cíl: herní filozofie s hloubkou Tetrisu — má vyžadovat **rychlost i úvahu**.

Owner komunikace v češtině, UI text anglicky (sentence case). Viz `CLAUDE.md` pro brand.

---

## Jádro smyčky

Deska balancuje na jednom podstavci. Hráč vybírá ze 3 nabídnutých předmětů (různá
váha, barva) a pokládá je na mřížku. Deska se naklání podle skutečného těžiště
(moment = Σ váha × vzdálenost od osy). Barevné zóny nahloučené u jednoho kraje:
předmět na své barvě = combo + ukotvení (už neklouže).

**Prahy náklonu (ladicí konstanty):**
- `< 8°` bezpečno (pod 3° po 10 s = bonus „perfect balance")
- `8–15°` neukotvené předměty kloužou k nižšímu kraji
- `> 15°` bod zvratu → deska se převrátí, slow-mo pád, game over

**Férovost (kritické):** hráč nikdy neprohraje „kvůli fyzice", jen kvůli vlastní
chamtivosti. Všechny 3 nabídnuté předměty musí být vždy umístitelné tak, aby hra
nekončila nevyhnutelně.

---

## Filozofie: „Skóre je dluh, který splácíš rovnováhou."

Skóre a rovnováha nejsou dvě věci vedle sebe — jsou **jeden zdroj**. Každý bod
nakloní svět proti tobě. Nemůžeš skórovat, aniž bys utrácel vlastní bezpečí.
Dovednost = kolik rizika nabrat, než si to vybereš zpět.

**Identita:** na rozdíl od Tetrisu, kde je deska mrtvá, **naše deska žije a je proti
tobě** — reaguje na každé rozhodnutí. To nemá žádná velká puzzle hra; to je náš hák.

### Proč v0.1 působí ploše (a co to řeší)

Prototyp má napětí (náklon = hrozba), ale chybí mu dvě věci z Tetrisu:

1. **Ventil / úleva.** Tetris se sám uklízí (smazaný řádek). Naše deska se jen plní
   a není jak ji vyčistit → hráč uvízne na plném stole a chybí hloubka.
2. **Vlastní hodiny.** Tetris tlačí padajícím dílkem. My netlačíme ničím → není
   důvod ke spěchu.

### Tři pilíře (každý žádá rychlost i úvahu)

1. **Napětí — skládání naklání svět.**
   Těžší / vzdálenější předmět = víc bodů i víc náklonu. *(hotovo v v0.1)*

2. **Úleva — dokončená zóna se „zhroutí" (obdoba smazaného řádku).**
   Zaplníš celou barevnou zónu předměty té barvy → zóna kolapsuje: bodový výbuch →
   váha se zvedne z desky → deska se srovná → uvolní se místo. Plný stůl přestává
   být slepá ulička a stává se vrcholem napětí. Dilema: dokončit zónu teď za jisté
   body, nebo ještě riskovat stohování pro větší combo?

3. **Hodiny — deska se houpe (setrvačnost, ne skok do úhlu).**
   Deska má hmotnost; každé položení je impuls. I skoro rovná deska ještě dojíždí
   předchozí tah, takže musíš **časovat** — položit do výkyvu, nebo proti němu.
   Zaváhání nechá náklon narůst přes bod návratu. Po každé vlně těžší houpání +
   rychlejší přesun zón. Balení promýšlíš, provedení jedeš na rytmus.

### Strop mistrovství

Číst výkyv desky · vybírat balance-bonus na poslední bezpečný stupeň · **řetězit
kolapsy zón** tak, že srovnání po jednom clearu připraví další — combo ekonomika
à la T-spiny / back-to-back v Tetrisu. Nováček přežívá, mistr diriguje váhu.

---

## Stav

### Prototyp v0.1 (hotovo) — `games/tipping/index.html`
Samostatný soubor, bez sdíleného JS. Three.js (WebGL2), žádný fyzikální engine —
těžiště a moment počítány přesně a deterministicky (self-test v konzoli). Tmavé
studio, deska na podstavci, spotlight shora, tyrkysové podsvícení, fialový rim,
¾ iso kamera, deska plní šířku (mobil i desktop). Ovládání: touch + myš + klávesy
1–3. Skóre: body + combo za zóny + perfect-balance bonusy. Konec ukazuje: počet
předmětů, max přežitý náklon, nejdelší combo.

Ladicí konstanty pohromadě v objektu `CFG` na začátku scriptu.

**Záměrně NEOBSAHUJE:** hloubku ostrosti, bloom, film grain, trávu, kosmetická
témata, zvuk, speciální předměty, reklamy, GA4, sdílení, ukládání.

**Známé limity v0.1:** jen napětí (chybí ventil i hodiny → viz filozofie výše);
plný stůl je slepá ulička; jediná externí závislost = Three.js z CDN (před portálem
vendornout/inlinovat kvůli Nevixo self-contained pravidlu a CSP portálů).

### v0.2 (další krok) — zprototypovat filozofii
Přidat dva klíčové mechanismy a osahat feel:
- **Kolaps zóny** (ventil) — dokončená barevná zóna se zhroutí: skóre + zvednutí
  váhy + srovnání desky + uvolnění místa.
- **Houpání desky** (hodiny) — setrvačnost + časování, eskalace po vlnách.

Až bude jádro bavit: standardní Nevixo výbava (save/progress, share hook, Ads
abstrakce, GA4 eventy), pak vendornout Three.js a zvážit portal build.
