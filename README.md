# ROB RUN — planer raida

Neslužbeni fan projekt za izmišljenu videoigru ROB RUN (Kefir). Ovaj projekt nije povezan s Kefir ni s RaidPlan.io. „Neonska stanica” je izmišljeni primjer, a karta je originalni SVG prikaz, ne službena karta igre.

## Pokretanje na računalu

Raspakiraj ZIP i dvoklikni `index.html` ili ga otvori u modernom pregledniku. Nisu potrebni instalacija, lokalni poslužitelj ni internet.

1. Isprobaj primjer „Neonska stanica” ili odaberi **Novi plan**.
2. Uredi naziv plana, dodaj faze i svakoj upiši naziv i bilješku. Fazu biraš gumbima iznad karte.
3. Klikni ili dodirni kartu da popuniš koordinate oznake ili izravno upiši **X** i **Y** od 0 do 100. X raste udesno, Y prema dolje. Unesi naziv, odaberi vrstu i klikni **Dodaj oznaku**. Za izmjene ili brisanje koristi popis ispod obrasca.
4. Za strelicu odaberi dvije različite oznake u istoj fazi. Ako pomakneš oznaku, strelica će je pratiti. Brisanjem oznake brišu se i vezane strelice.
5. Klikni **Izvezi JSON** da spremiš ili podijeliš plan. Primatelj otvara planer i bira **Uvezi JSON**. Uvoz zamjenjuje trenutni plan tek nakon provjere i potvrde.

## Objava na GitHub Pages

1. Na GitHubu otvori **New repository**. Kreiraj javni repozitorij (npr. `robrun-raid-planner`) i označi **Add a README file** da se odmah stvori grana `main`.
2. Raspakiraj ovaj ZIP. U repozitoriju, na kartici **Code** i grani **main**, odaberi **Add file → Upload files**. Prenesi pojedinačne datoteke `index.html`, `README.md` (zamjenjuje početni README) i `.nojekyll` u **korijen** repozitorija. Nemoj prenijeti ZIP ni cijelu nadređenu mapu. `.nojekyll` je skrivena datoteka; prikaži skrivene datoteke u upravitelju datoteka ako je ne vidiš.
3. Odaberi **Commit changes** i potvrdi spremanje izravno na `main`. Na kartici **Code** provjeri da su sve tri datoteke na istoj razini. Ako preglednik preskoči `.nojekyll`, dodaj je u korijen putem **Add file → Create new file**. Upiši `.nojekyll` kao naziv, ostavi sadržaj prazan i potvrdi **Commit changes** na `main`.
4. Otvori **Settings → Pages**. Pod **Build and deployment** postavi **Source** na **Deploy from a branch**. Pod **Branch** odaberi **`main`** i **`/ (root)`**, zatim klikni **Save**.
5. Pričekaj da GitHub prikaže adresu na stranici **Pages** (obično `https://KORISNIK.github.io/robrun-raid-planner/`). Nije potreban vlastiti workflow.

## Ograničenja

- Promjene su samo u otvorenoj kartici. Osvježavanje ili zatvaranje vraća demo; spremi JSON prije izlaska. Nema prijave, sinkronizacije, dijeljenog uređivanja ni poveznica s podacima plana.
- Format uvoza je UTF-8 JSON verzije 1, do 512 KiB: najviše 10 faza, 40 oznaka i 60 strelica po fazi. Podaci iz drugih planera nisu podržani. Uvezene bilješke i nazivi prikazuju se kao običan tekst.
- Bliske oznake mogu se preklapati na karti, a vrlo kratke strelice mogu biti zaklonjene. Pune podatke možeš pročitati u popisima.
- Svi podaci obrađuju se u pregledniku; planer ništa ne šalje. Ako objavljuješ repozitorij, nemoj u njega stavljati privatne izvezene planove.
