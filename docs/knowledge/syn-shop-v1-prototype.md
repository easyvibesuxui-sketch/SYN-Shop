# Syniotec Shop — V1 prototype (SAM / RAM): სესიის შეჯამება

> ჰენდოფი სხვა AI აგენტისთვის, რომელიც ამ ჩატს ვერ ხედავს. ბოლო მდგომარეობა: `main` @ `3ea14d4` (2026-11-25).
> პაროლები, ტოკენები და გასაღებები აქ არ არის და არც სჭირდება.

---

## 1. მიზანი

- **რას ვაკეთებდით:** Syniotec-ის Shop-ის კლიკებადი პროტოტიპი. ის SAM და RAM აპლიკაციებშია ჩაშენებული.
- **ვისთვის:** მომხმარებელი (სამშენებლო კომპანია) ყიდულობს Syniotec-ის ტელემატიკის hardware-ს და პასიურ tag-ებს.
- **შედეგი:**
  - ცოცხალი პროტოტიპი GitHub Pages-ზე;
  - დეველოპერის handoff დოკუმენტი;
  - zip პაკეტი ფრონტ-ენდისთვის;
  - ეკრანები Figma-ში.
- **ბიზნეს-ლოგიკა:** V1-ში შეკვეთა არის **order request** და არა ყიდვა. ონლაინ გადახდა არ არის. Syniotec შეკვეთას განიხილავს, ამუშავებს და ინვოისს ცალკე უგზავნის.
- **დიზაინი:** ყველაფერი აწყობილია მომხმარებლის საკუთარ **Syn design system**-ზე (React კომპონენტები + tokens). ბოლო ეტაპზე მოთხოვნა იყო „targeted adjustment, not a redesign“: დიზაინი რჩება, იცვლება მხოლოდ მითითებული წესები.

---

## 2. რა გაკეთდა

### ეკრანები და overlay-ები

ყველა route hash-ზეა (`#/...`).

| ეკრანი | Route | შინაარსი |
|---|---|---|
| Shop | `#/shop` | კატეგორიების რიგი „What do you want to track?“, „How ordering works“ 3 ნაბიჯი, ფილტრები, ძებნა, sort, Grid / List, product cards |
| Product | `#/product/<SKU>` | გალერეა, specs, დოკუმენტები, availability, ფასი ან „Price on request“, MOQ / packaging, quantity stepper |
| Submit order request (checkout) | `#/checkout` | ფორმა (company read-only, დანარჩენი prefilled და რედაქტირებადი), PO / reference, comment, summary |
| Confirmation | `#/confirmation/<id>` | „Order request submitted“ |
| Requests › Orders | `#/requests/orders` | ორგანიზაციის ყველა შეკვეთა, „Submitted by“ სვეტი |
| Requests › Price requests | `#/requests/price-requests` | ორგანიზაციის ყველა ფასის მოთხოვნა |
| Order detail | `#/requests/orders/<id>` | timeline, „Messages from Syniotec“, items, info |
| Overlays | — | Cart drawer, Quick order („Order by SKU“) drawer, Price request dialog, Order drawer, Price request drawer, „Cancel order?“ dialog |
| სხვა მდგომარეობები | — | loading (skeleton), error + Try again, empty, „You don’t have access to the Shop“ |

- ძველი ბმულები გადამისამართდება: `#/orders` → Requests, `#/admin` → Shop. Shop Admin წაშლილია.
- **Prototype pill** (ქვედა მარცხენა, dashed) პროდუქტის ნაწილი არ არის, მხოლოდ დემოსთვისაა. ის რთავს:
  - SAM / RAM;
  - Shop access;
  - slow loading;
  - loading fails once;
  - next submission fails;
  - კალათის ფასის შეცვლას;
  - კალათის პროდუქტის მიუწვდომლად გადაქცევას;
  - Reset demo data-ს.

### მთავარი ფაილები (`syn-shop` რეპო)

| ფაილი | რა არის |
|---|---|
| `src/data.ts` | ტიპები, დემო კატალოგი (19 პროდუქტი), seed orders / price requests, helper-ები: `isListed`, `canOrder`, `hasPrice`, `minQty`, `packSize`, `qtyProblem`, `suitableTerms`, `plural`, `money` |
| `src/store.tsx` | state: routes, კალათა (`addLines`, `addToCart`, `setQty`, `reorder`), `submitOrder` (async, შეიძლება ჩავარდეს), `cancelOrder`, `requestPrice`, prototype settings, `useLoad`, toasts, localStorage (`VERSION = 'syn-shop-v5'`) |
| `src/App.tsx` | top bar (SAM / RAM wordmark), rail, Shop access, routing |
| `src/pages/ShopPage.tsx` | კატალოგი, `CardBuy` (card-ის + / stepper), `BuyControls` (list view), ფილტრები, `TermBar` |
| `src/pages/ProductPage.tsx` | პროდუქტის გვერდი |
| `src/pages/CheckoutPage.tsx` | order request ფორმა |
| `src/pages/ConfirmationPage.tsx` | დადასტურების გვერდი |
| `src/pages/OrdersPage.tsx` | `RequestsPage`, `OrderDrawer`, `OrderDetail`, `PriceRequestDrawer`, `OrderMessages`, `useCancelOrder`, `OrderTimeline` |
| `src/CartDrawer.tsx` | კალათა, `CartNotices`, `CartLines` |
| `src/QuickOrder.tsx` | Quick order და `parseQuickOrder` (მხოლოდ SKU) |
| `src/PriceRequest.tsx` | ფასის მოთხოვნის დიალოგი |
| `src/PrototypePanel.tsx` | დემო პანელი |
| `src/parts.tsx` | საერთო ნაწილები: `QuantityStepper` (typeable, min, validation, `onValidChange`), `OrderUnitNote`, badges, `LoadError`, `TableSkeleton`, `Summary`, `ShopHeader` |
| `src/termIcons.tsx` | კატეგორიების აიქონები (Syn + Syn-სტილში დახატული), ფიქსირებული სისქე და red accent |
| `src/i18n.ts`, `src/i18n-de.ts` | `t("English text", args)`; გერმანული ლექსიკონი (~668 ჩანაწერი) |
| `src/shop.css` | ყველა სტილი Syn tokens-ზე |
| `syn/` | Syn ბიბლიოთეკის სრული ასლი (Syn-Design-System `8428dc1`), alias `@syn` |
| `.github/workflows/pages.yml` | `main`-ზე ყოველი push აბილდებს და `gh-pages`-ზე აქვეყნებს |

### გარე არტეფაქტები

- **Live:** https://easyvibesuxui-sketch.github.io/SYN-Shop/
- **Handoff doc** (Claude Docs, ინგლისურად): https://claude.ai/artifact/TjaTV6Mm8jsmBTTsp9Yt4m
  - სექციები: Screens, Key behaviours, Visual rules, Fonts, Icons, Tokens, Syn components, Data model, Backend and infrastructure, Language, Code map, Open questions;
  - შეიცავს screen-map დიაგრამასაც.
- **Handoff zip** (მომხმარებელს გადაეცა ჩატში, რეპოში არ არის): `SYN-Shop-handoff/`
  - `01-handoff-document` — PDF + MD;
  - `02-source` — კოდი;
  - `03-icons` — 20 კატეგორია × 3 ვარიანტი + Shop-ის საკუთარი აიქონები;
  - `04-screens` — EN / DE × 1440 / 375 + 1920, 33 მდგომარეობა თითოეულში;
  - `05-design-tokens`;
  - `06-fonts` — Montserrat;
  - `README.md`.
- **Figma:** ფაილი „SAM (Design)“, fileKey `Y9mIWBhREjY2aJotdjw3YQ`, გვერდი „Shop“ (node `17722:100258`).
  - 26 ეკრანი (EN, 1440), 4 Section-ში: Shop & product, Cart & checkout, Requests, Overlays & states.
  - რედაქტირებადი ლეიერებია `html_to_figma`-თი, Syn library-ის კომპონენტებზე **არ** არის მიბმული.
  - **ეს ეკრანები ბოლო ცვლილებებამდელია** (MOQ, messages, wording) — იხ. §5.

---

## 3. გადაწყვეტილებები და მიზეზები

1. **Shop Admin წაიშალა.** პროდუქტების, ფასებისა და შეკვეთების მართვა DMS Admin-შია (V1 scope).
2. **Availability ≠ pricing.** ორი ცალკე ელემენტია: status badge და ფასი ან „Price on request“. მარაგის რაოდენობა არსად ჩანს. მარაგის გარეშე პროდუქტის შეკვეთა შეიძლება.
3. **Requests ორგანიზაციის დონეზეა.** ყველა ხედავს კომპანიის ყველა შეკვეთას და ფასის მოთხოვნას, „Submitted by“-ით.
4. **სტატუსები:** Submitted → Confirmed → Shipped → Completed. Rejected და Cancelled საბოლოოა. „Processing“ არ არსებობს. Cancel შეიძლება მხოლოდ Submitted სტატუსში, დიალოგის ზუსტი ტექსტით.
5. **Quantity:**
   - typeable stepper; მინიმუმი = MOQ; maximum არ არის (999 მოთხოვნით მოიხსნა);
   - არასწორი შეყვანა აჩვენებს ვალიდაციის შეტყობინებას და ბლოკავს მოქმედებას;
   - **Packaging unit მხოლოდ ინფორმაციაა.** პაკეტის ჯერადობა არ მოითხოვება. ეს ვარაუდია, მომხმარებელს დასადასტურებლად ეცნობა.
   - **რატომ არა Syn `QuantityField`:** ის ყოველ კლავიშზე `min`-მდე clamp-ავს, ამიტომ MOQ-ზე ქვემოთ აკრეფა შეუძლებელია. თან ვიზუალი შეიცვლებოდა, მომხმარებელმა კი დიზაინის შენარჩუნება ითხოვა. ამიტომ Shop-ის `QuantityStepper` გაკეთდა typeable.
6. **Quick order მხოლოდ SKU-ზე მუშაობს**, სახელით ძებნის გარეშე. Case და space / hyphen არ აქვს მნიშვნელობა.
7. **Wording:**
   - არსად ეწერება მიწოდების კონკრეტული თარიღი (structured delivery dates V1-ში არ არის);
   - არ ჰპირდება email-ს ყოველ სტატუსზე, მხოლოდ „relevant order updates“-ზე;
   - confirmation: „submitted and will be processed by Syniotec“.
8. **„Messages from Syniotec“** read-only სექციაა drawer-სა და detail page-ზე. Chat ან reply არ არის.
9. **Backend:** მომხმარებელს ცალკე API spec და backend requirements აქვს. კალათა browser-local რჩება. Permissions, translations, notifications და filter values მათი არსებული ინფრასტრუქტურიდან მოდის. ამიტომ handoff-იდან ამოვიღე ჩემი შემოთავაზებული API ცხრილი.
10. **კატეგორიების რიგი („Suitable for“):**
    - მნიშვნელობები მხოლოდ პროდუქტის საკუთარი „Suitable for“ ტექსტიდან მოდის (მომხმარებლის წესი);
    - იყოფა მძიმეებზე, შემდეგ 6 შედგენილი ფრაზა იყოფა ნაწილებად, რომ არაფერი გამეორდეს (`compoundTerms`, `src/data.ts`);
    - 1920px-ზე ერთ ხაზზე უნდა ეტეოდეს სქროლის გარეშე, EN-ზეც და DE-ზეც.
11. **აიქონები:**
    - Syn-ის აიქონი, სადაც ბიბლიოთეკაში არსებობს: equipment, navbar-2, categories, inventory, maintenance, ignition-key;
    - დანარჩენი 14 Syn-სტილში დაიხატა (20×20 grid, cab windows, hub wheels);
    - ყველას ერთნაირი ხაზის სისქე აქვს (1.0) და ერთი ზომა (side views 18.6 სიგანე ერთ ground line-ზე, square 16×16);
    - selected = შავი + ერთი დეტალი brand წითლით (`.shop-term-icon__accent`).
12. **Deploy მხოლოდ GitHub Pages-ზე** (Vercel არა; მომხმარებლის წესი).

---

## 4. ტექნიკური დეტალები

- **Repo:** `easyvibesuxui-sketch/SYN-Shop` (ლოკალურად `syn-shop`), branch **`main`**.
  - `main`-ზე პირდაპირ push მომხმარებლის დამკვიდრებული workflow-ა (Pages deploy).
  - commit-ის ბოლოს attribution ხაზები ემატება.
- **Design system repo:** `easyvibesuxui-sketch/Syn-Design-System`, branch `claude/eager-hopper-ji8for`, PR #2 (base `claude/blissful-heisenberg-e3wa0t`). Shop-ის კოპია `syn/`-შია `8428dc1`-ზე.
- **Stack:**
  - Vite + React 18 + TypeScript; hash routing; `@syn` alias → `syn/`;
  - `@fontsource/montserrat`; ABC Favorit Expanded ფასიანია და რეპოში არ არის.
- **ბრძანებები:**
  - `npm install`;
  - `npm run dev` (ჩვენ `npx vite --port 5200 --strictPort`-ს ვიყენებდით);
  - `npm run build` (typecheck + build);
  - `npx tsc --noEmit -p .`.
- **localStorage:** `syn-shop-v5:*` (products, orders, cart, price-requests, settings); ენა — `syn-shop-v3:lang`. მონაცემთა ფორმის შეცვლისას `VERSION` გაზარდე `store.tsx`-ში.
- **მონაცემები (`src/data.ts`):**

  ```
  Product:
    id (SKU), name, category, type, price (0 = Price on request),
    status: Published | Draft | Archived,
    availability: Available | Available on request | Temporarily unavailable,
    minQty?, packSize?,
    specs [['Suitable for', ...], ...], image, gallery, connectivity, power, ip, badge

  Order:
    id SO-<year>-<5 digits>, date, time, orderedBy, contactName, email, phone, org,
    items[{id, name, qty, price, type, image}], total,
    status: Submitted | Confirmed | Shipped | Completed | Rejected | Cancelled,
    reason?, trackingNumber?, messages?[{date, text}],
    address, billing, reference, comment, history[[status, timestamp]]

  PriceRequest:
    id PR-<year>-<4 digits>, productId, productName, qty, note, date,
    requestedBy, email, phone, status: Submitted | Responded, respondedAt?

  CartLine:
    productId, qty (≥ minQty, მაქსიმუმი არ აქვს), price (ფასი დამატების დროს)
  ```

- **i18n:** ყველა ხილული ტექსტი `t("English")`-ით გადის. ახალი ტექსტის დამატებისას აუცილებლად დაამატე `src/i18n-de.ts`-ში. DE კომპოზიტებში soft hyphen-ები (`­`) გამოიყენება, რომ კატეგორიების რიგი ჩაეტიოს.
- **მომხმარებლის ვიზუალური წესები:**
  - labels — ABC Favorit (Medium); აღწერები — Montserrat 12px Silver Chalice (`--syn-text-muted`);
  - drawer footer 88px, footer-ის ღილაკები 36px;
  - cart — icon-only outlined ღილაკი, badge 16px;
  - Syn library-ის დაცვა;
  - 360px-ზე გვერდითი სქროლი არ უნდა იყოს.
- **ტესტ-სკრიპტები:** წინა კონტეინერის scratchpad-ში იყო და **აღარ არსებობს**. Playwright Chromium წინასწარ დაყენებულია (`require('playwright')`). ისინი:
  - გადიოდნენ ყველა მდგომარეობას (EN / DE × 1440 / 375);
  - ამოწმებდნენ console errors-ს და `scrollWidth`-ს;
  - იღებდნენ screenshot-ებს.
- **Figma import-ის ხრიკი (თუ ხელახლა დაგჭირდება):**
  - გვერდის DOM + CSS + base64 სურათები და ფონტები → self-contained HTML → `html_to_figma`;
  - კონვერტერი 1280×720 viewport-ს იყენებს, ამიტომ `vh` / `vw` → px და `position: fixed` → `absolute`;
  - dialog-ებს ცალკე backdrop div სჭირდება;
  - import-ის შემდეგ Figma-ში backdrop dialog-ის ქვეშ ჩასვი.
  - `mcp.figma.com` Default environment-ის allowlist-ს დაემატა.

---

## 5. რა დარჩა / ცნობილი პრობლემები

1. **Figma-ს ეკრანები მოძველებულია.** აკლიათ ბოლო ცვლილებები: MOQ / packaging, typeable stepper, Messages from Syniotec, ახალი wording, SKU-only Quick order. მომხმარებელს შევთავაზე ხელახალი import; პასუხი ჯერ არ მოსულა.
2. **მოსადასტურებელია:**
   - packaging unit მხოლოდ ინფორმაციაა, თუ რაოდენობა პაკეტის ჯერადი უნდა იყოს?
   - MOQ / packaging-ის დემო მნიშვნელობები (tags 5–50) ნიმუშებია; რეალური მნიშვნელობები პროდუქტის მონაცემებიდან მოვა.
3. **Open questions handoff-იდან:**
   - პროდუქტის ფოტოები dev host-იდან იტვირთება (`sam.dev.syniotec.com`);
   - დოკუმენტების რეალური ფაილები აკლია;
   - rejection / cancel მიზეზები: free text თუ ფიქსირებული სია?
   - tracking: მხოლოდ ნომერი თუ carrier + ბმული?
   - VAT და მიწოდების ხარჯები;
   - მიწოდების ქვეყნების სია;
   - equipment link;
   - გერმანული ტერმინოლოგიის review;
   - ABC Favorit-ის ლიცენზია;
   - top bar-ის placeholder-ები.
4. **`src/shop.css` review-ების განმავლობაში გაიზარდა.** ბევრი selector ქვემოთ თავიდანაა განსაზღვრული (ბოლო წესი იგებს) და consolidation სჭირდება.
5. **Syn-Design-System PR #2 ღიაა.** იქ Syn icons და Select-ის mobile fix არის.

---

## 6. ტერმინები და ბიზნეს-ლოგიკა

- **Syniotec** — კომპანია, რომელიც ყიდის მწარმოებლისგან დამოუკიდებელ ტელემატიკას სამშენებლო ტექნიკისთვის.
- **SAM** — Syniotec-ის პლატფორმა (asset / equipment management). Shop მის შიგნითაა.
- **RAM** — Syniotec-ის მეორე აპლიკაცია (rental / asset management). Shop იქაც ზუსტად ისე მუშაობს, იცვლება მხოლოდ wordmark.
- **DMS Admin** — Syniotec-ის შიდა admin. მართავს პროდუქტებს, ფასებს, availability-ს, შეკვეთის სტატუსებს, reason-ს, tracking-ს, messages-ს და price request-ების პასუხებს. Shop-ში admin UI არ არის.
- **Order request** — შეკვეთის მოთხოვნა, არა ყიდვა. გადახდა არ არის, ინვოისი ცალკე მოდის.
- **Price on request** — პროდუქტს გამოქვეყნებული ფასი არ აქვს. შეკვეთა გამორთულია, მის ნაცვლად „Request a price“. პასუხი email-ით მოდის, request გადადის „Responded“-ში. Quotation acceptance ან შეკვეთად გადაქცევა არ არის.
- **Availability:**
  - **Available** — მარაგშია;
  - **Available on request** — მარაგში არ არის, მაგრამ შეკვეთა შეიძლება;
  - **Temporarily unavailable** — შეკვეთა გამორთულია.
- **Product status:** Published (ჩანს), Draft და Archived (დამალულია; Archived ძველ შეკვეთებში „No longer offered“-ად ჩანს).
- **MOQ / packaging unit** — მინიმალური შეკვეთის რაოდენობა ცალებში და ცალების რაოდენობა ერთ პაკეტში.
- **Suitable for** — პროდუქტის spec, საიდანაც კატეგორიების ფილტრი იგება.
- **Active telematics / Passive tags** — category ფილტრის ორი მნიშვნელობა (Hardware / Tags).
- **Order again** — ძველ შეკვეთას კალათაში აბრუნებს დღევანდელი ფასებითა და availability-ით. მიუწვდომელს ტოვებს და ასახელებს, რაოდენობას MOQ-მდე ზრდის.
- **Out of scope V1:** payments, variants, quotations, partial shipments, automated backorders, customer approval of modified orders, returns / warranty, Shop-specific permissions / translations, cross-application order history, advanced inventory.
