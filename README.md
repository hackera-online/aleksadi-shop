# Алекс Ади – онлайн магазин (shop.tapicerskiuslugi.bg)

Статична страница (без build стъпка) за диван „Вълна“: тройка, двойка и фотьойл, с избор на дамаска DAVIS QUELLE (22 цвята), размери, футър и бутон за безплатен оглед.

## Файлове
| Файл | За какво е |
|---|---|
| `index.html` | цялата страница (снимките са вградени в нея) |
| `og-troika.jpg` | снимката, която се показва при споделяне на линка (тройката) |
| `favicon.png`, `apple-touch-icon.png` | икони |
| `404.html` | страница за грешка |
| `robots.txt`, `sitemap.xml` | за търсачките; вече са със `shop.tapicerskiuslugi.bg` |
| `wrangler.toml`, `.assetsignore` | деплой в Cloudflare Workers |
| `CNAME` | само за GitHub Pages |

## 1. Качване в GitHub
```bash
cd shop-tapicerskiuslugi
git init
git add .
git commit -m "Магазин Алекс Ади – диван Вълна"
git branch -M main
git remote add origin https://github.com/hackera-online/aleksadi-shop.git
git push -u origin main
```
Преди това създай празно репо `aleksadi-shop` в GitHub (без README).

## 2. Публикуване – вариант А: Cloudflare Workers (препоръчан)
Подходящ е, ако `tapicerskiuslugi.bg` е добавен в Cloudflare (DNS зоната е там).

1. В терминал: `npx wrangler deploy`. Първият път ще поиска вход в Cloudflare.
2. Cloudflare → Workers & Pages → `aleksadi-shop` → Settings → Domains & Routes → Add → Custom domain → `shop.tapicerskiuslugi.bg`. DNS записът се създава автоматично.
3. Или за автоматично свързване с GitHub: Workers & Pages → Create → Import a repository → избери `aleksadi-shop`. Всеки `git push` ще публикува сайта.

Ако домейнът е другаде (не в Cloudflare), или го прехвърли DNS-а към Cloudflare, или ползвай вариант Б.

## 3. Публикуване – вариант Б: GitHub Pages
1. GitHub → репото → Settings → Pages → Deploy from branch → `main` / root.
2. В Custom domain въведи `shop.tapicerskiuslugi.bg` и включи Enforce HTTPS (файлът `CNAME` вече е в репото).
3. При доставчика на домейна добави DNS запис: тип `CNAME`, име `shop`, стойност `hackera-online.github.io` (ако репото е в организацията `hackera-online`; иначе `<потребител>.github.io`).
4. Изчакай до няколко часа за DNS и сертификата.

## 4. След публикуване – проверка
- Отвори `https://shop.tapicerskiuslugi.bg/`: трябва да се показва тройката.
- Пробвай менюто, смяната на цветовете, двойката и фотьойла (линковете `#dvoika`, `#troika`, `#fotyoil`).
- Прати линка във Viber или Facebook: трябва да излиза снимката на тройката. Ако не излиза, използвай Facebook Sharing Debugger (developers.facebook.com/tools/debug) за изчистване на кеша или прати линка с `?v=2` в края.

## Бележки
- Продуктите са в една страница и се сменят с `#dvoika`, `#troika`, `#fotyoil`. За търсачките това е един адрес. Ако искаш всеки продукт да се индексира отделно, трябва да се разделят на отделни страници.
- Цената и снимките на двойката, кодовете на продуктите и името на дамаските са временни; допълни ги, когато имаш данните.
- Сумата за 12 вноски (UniCredit) е ориентировъчна, а бутонът не води към заявка. Свържи го след уговорка с UniCredit.
- Линковете във футъра („Услуги“, „Навигация“) сочат към секции на главния сайт и тук не работят, докато не ги насочиш към `https://tapicerskiuslugi.bg/#...` (или към реалния адрес на главния сайт).
- „Добави в количката“ и „Безплатен оглед“ са демо. Оглед набира 0894 371 333, количката само брои.
