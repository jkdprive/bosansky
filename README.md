# bosansky.eu

Osobní prezentace připravená k nasazení přes **GitHub Pages** na vlastní doménu `bosansky.eu`.

## Obsah balíčku
- `index.html` – kompletní jednostránkový web (včetně záložních dat obrázků pro lokální náhled bez rozbalení)
- `assets/hero.jpg` – hlavní fotografie (dvě dámy u černého Bentley s mužem v černém obleku v pozadí)
- `assets/silhouette-left.jpg` – levá postranní chiaroscuro fotografie ženy v odvážných večerních šatech
- `assets/silhouette-right.jpg` – pravá postranní chiaroscuro fotografie ženy v odvážných večerních šatech
- `CNAME` – přednastavená doména `bosansky.eu` pro GitHub Pages
- `.nojekyll` – vypíná zpracování přes Jekyll pro okamžité servírování statických souborů

## Postup nasazení na GitHub Pages
1. Rozbalte celý obsah tohoto ZIP archivu (zachovejte složku `assets/`).
2. Vytvořte na GitHubu nový repozitář (např. `bosansky-eu`) a nahrajte do jeho kořenového adresáře všechny rozbalené soubory i složku `assets`.
3. Otevřete v repozitáři **Settings → Pages**.
4. V sekci **Build and deployment** vyberte **Deploy from a branch**, zvolte větev `main` a složku `/ (root)` a klikněte na **Save**.
5. V sekci **Custom domain** se automaticky načte `bosansky.eu` ze souboru `CNAME` – zaškrtněte **Enforce HTTPS**.
6. U registrátora domény `bosansky.eu` nastavte DNS záznamy typu `A` směřující na IP adresy GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
