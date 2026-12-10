# 07. Ещё 15 рутин: частота, доверие агенту, кто получает деньги

Дата: 10.12.2026. Дополняет [01-frequency.md](01-frequency.md) и [04-trust-pay.md](04-trust-pay.md), их цифры здесь не повторяю. Только открытые источники, людей не опрашивал.
Пометки: **оценка** = мой расчёт из опубликованных цифр (формула рядом); **нет данных** = открытых цифр не нашёл; **UK**, **США**, **глоб.** = данные не по ЕС.

## Коротко

1. Новые рутины по частоте сильно уступают продуктам (около 27 оплат в месяц): доставка еды около 1 раза в месяц у активного клиента (до 3,5 у самых активных), такси около 2, снятие наличных около 3, врач 0,5-0,8, возвраты около 0,5. Страховку продлевают и оператора меняют раз в год или реже.
2. Выше всего готовность отдать агенту целиком у двух банковских рутин: управлять подписками и договорами 47% в Германии, отменять ненужные подписки без спроса 41% в UK. Добиваться возврата денег 36% в UK. Оплату покупок агенту отдали бы только 8% ([04-trust-pay.md](04-trust-pay.md)).
3. Бытовые заказы (еда, такси, столик, билеты) агенту отдали бы 38-56% на ступени «найти и предложить», оплатить без контроля около 20%. Но здесь деньгам банка нечего добавить: платит и так приложение, а агентские интеграции Uber, OpenTable, Ticketmaster в ChatGPT работают в США, Европа исключена.
4. За удобство в доставке и такси уже платят подпиской: через Deliveroo Plus идёт 44% заказов, у Uber One 46 млн участников и около половины заказов (**глоб.**). За бронь столика, запись к врачу и билеты человек не платит, платит заведение.
5. Деньги теряют там, где договор продлевается сам: 37% в ЕС платили за забытую подписку; лояльные клиенты в Ирландии переплачивают за страховку жилья 32%; конвертация в валюту карты за границей (DCC) дороже на 2,6-12%, а выбирают её 47-60%.
6. Самозанятые тратят на бухгалтерию 5-17 часов в месяц и уже платят сервису или бухгалтеру. Сортировку расходов готовы отдать ИИ без пошагового одобрения 64%, подачу декларации только 39%.
7. Премиум-пакеты банков продают поездки (страховка, лаунжи, обмен, eSIM) и партнёрские подписки. Живой консьерж почти не нужен: он есть примерно у 1% держателей счетов в UK. Ради благ премиум-картой пользуются 17%, ценят компенсацию задержки рейса (55%) и защиту покупок (46%). Платят за защиту денег, а не за «сделай за меня».

---

## 1. Сводная таблица 15 рутин

Частота в месяц на человека, если не сказано иное. Ступени готовности: совет / подготовить / оплатить с подтверждением / сам. Первые строки курсивом для сравнения, из [01-frequency.md](01-frequency.md) и [04-trust-pay.md](04-trust-pay.md).

| Рутина | Частота в месяц | Готовность отдать агенту | Кто сейчас получает деньги | Источник |
|---|---|---|---|---|
| *Продукты (оплаты)* | *около 27* | *собрать корзину 16-41%, оплатить 8-10%* | *магазин, подписка на доставку* | *01, 04* |
| *Переводы людям* | *2-4* | *нет данных* | *никто* | *01* |
| *Счета (связь, коммуналка)* | *1 на каждый* | *энергосчета 39%* | *никто* | *01; Sopra Steria 2026* |
| *Поездка самолётом* | *около 0,04 (0,5 в год)* | *бронь 7-10%* | *агентство, платформа* | *01, 04* |
| 1. Доставка еды | 0,8-1,1 у активного клиента JET (**оценка**); 3,5 у клиента Deliveroo, который заказывал в этом месяце; за 3 мес. заказывали 19,8% людей | 56% (7 стран, **глоб.**); UK 46%; оплатить без контроля 20% | подписки: Deliveroo Plus (44% заказов), Wolt+ (1 млн), Just Eat+ | JET 2024; Deliveroo 2024; Worldpay 2025, 2026; Wolt |
| 2. Такси и каршеринг | около 2 у райдера FreeNow (**оценка**, грубая); за 3 мес. вызывали 5% | вызов такси 53% (ES); полностью делегировать 12% | подписки: Uber One (46 млн, **глоб.**), Bolt Plus | Eurostat 2025; Lyft; Uber 2025; AstraRicerche 2026 |
| 3. Врач, салон, телемедицина | врач 0,5-0,8 (6-9 в год); запись через Doctolib до 0,4; парикмахер 0,3 | запись к врачу 50% (20 стран) | пациент не платит; салоны платят платформе 20-35% за нового клиента | Eurostat 2024; Doctolib 2026; STADA 2026; Treatwell |
| 4. Бронь столика | **нет данных** на человека; 53% едят вне дома раз в месяц и чаще (DE), 50% бронировали онлайн | 52% (ES); оплатить без контроля 20% (**глоб.**) | гость не платит, платит ресторан | METRO/YouGov 2025; AstraRicerche 2026; Worldpay 2026 |
| 5. Возвраты | около 0,5 у онлайн-покупателя (**оценка**, DE: 5,1 заказа в месяц × 9,5% возвратов) | добиться возврата, оспорить списание 36% (**UK**) | отдельного рынка в ЕС нет (**нет данных**) | ibi research 2025; Bitkom 2025; Attest 2026 |
| 6. Подписки: отмена и контроль | решение около 0,1-0,3 (**оценка**: 3,2 подписки, пересмотр раз в год); 37% платили за забытую | управлять подписками 47% (DE); отменять без спроса 41% (**UK**) | Aboalarm от 6,49 € за отмену, Finanzguru Plus; Rocket Money (**США**) | ЕК 2024; Visa/forsa 2025; Attest 2026; OMR |
| 7. Страховки | продление раз в год на полис (около 0,1); страховой случай 2-9% полисов в год | покупка 36% (8 стран); помочь заполнить заявку 47%; самому продлевать 16% (**США**) | сравнители и брокеры; переплата за лояльность до 32% | Sopra Steria 2026; Guidewire 2026; FCA 2025; Central Bank of Ireland |
| 8. Связь и роуминг | смена оператора 16% в год (**UK**, около 0,01); 31% ездили по ЕЭЗ за 2 года | подобрать тариф 49% (**глоб.**) | доплаты за роуминг у 19% поехавших; продавцы eSIM | Eurobarometer 560; Ofcom 2025; Capgemini 2025 |
| 9. Скинуться, разделить счёт | **нет данных** о частоте; Tricount около 1 000 € в год на пользователя (**оценка**) | **нет данных** | никто, всё бесплатно | bunq 2024; Monzo 2025 |
| 10. Подарки и цветы | 2-3 повода в год; цветы раз в 2-3 месяца у 20% | **нет данных** (одежда 14%, DE) | доставка и флорист | HDE 2026; AMI; IPM 2026; Visa/forsa 2025 |
| 11. Бытовое и аптека онлайн | лекарства онлайн 14,6% людей за 3 мес.; Redcare 0,27 заказа (3,3 в год) | лекарства и здоровье 16%; повтор заказа лекарств 42% (**глоб.**) | аптека напрямую | Eurostat 2024; Redcare 2025; Sopra Steria 2026; Capgemini 2025 |
| 12. Билеты на события, кино | билеты онлайн 29% людей за 3 мес.; кино 0,12 (1,4 в год) | события 38% (DE); кино 63% (**глоб.**) | сервисный сбор, не за удобство | Eurostat 2025; UNIC 2025; Visa/forsa 2025; Worldpay 2025 |
| 13. Налоги и бухгалтерия самозанятого | НДС раз в месяц или квартал; счета и чеки каждую неделю; 5-17 ч в месяц | сортировка расходов без одобрения каждого шага 64%, декларация 39% | сервис 25-60 € или бухгалтер 40-200 € в месяц | Kontist; Remote Work Europe 2026; taktwert; GestOK; Sage 2026 |
| 14. Наличные и обмен | снятие около 3 (**оценка**, DE) | **нет данных** | наценка банков на курс 3,9%, DCC 2,6-12% | Bundesbank 2023; BEUC 2017; Wise/HLN 2025 |
| 15. Кешбэк и скидки | пассивно, с каждой покупкой; в программах лояльности 61% | найти лучшую цену 34% | никто из людей; порталы получают от магазина до 8% | Payback; Mando/YouGov; Ipsos 2024; Atolls |

### Детали к таблице

- **Доставка еды.** JET 2024: Северная Европа 269 млн заказов на 30 млн активных клиентов, около 9 в год; UK и Ирландия 242 млн на 18 млн, около 13,4 в год (**оценка**).
- **Такси.** FreeNow: 6,3 млн райдеров в 9 странах ЕС и UK, около 27 поездок в год (**оценка**: (около 1 млрд поездок Lyft и FreeNow минус 828 млн Lyft) / 6,3 млн, грубо). Каршеринг: **нет данных**.
- **Возвраты.** Германия: возвращают 9,5% онлайн-заказов при 5,1 заказа в месяц, значит около 6 возвратов в год (**оценка**). 49% хоть раз оставили товар, потому что вернуть сложно (Bitkom 2025, n=978). Банк видит и списание, и приход возврата, а чарджбэк запускает только банк, выпустивший карту.
- **Подписки.** Еврокомиссия: 18% часто и 19% иногда платят за забытую подписку, 44% сталкивались с нежеланным автопродлением. Aboalarm и Volders вместе 110-150 тыс. отмен в месяц (2022-2023). Revolut и N26 блокируют списание, но договор не расторгают.
- **Страховки.** Германия: к 01.01.2026 сменили автостраховщика около 1,5 млн человек, экономия 139 € при взносе 769 €. Ирландия: клиенты со стажем 9+ лет переплачивают +14% за авто и +32% за жильё. 94% хотят подтверждать каждую транзакцию агента (Sopra Steria 2026).
- **Скинуться.** Tricount (bunq): около 16 млн пользователей разделили 16,4 млрд € в 2024. UK, Monzo 2025: 55% регулярно платят за других и теряют £61 в год, 68% неловко просить деньги назад.
- **Налоги самозанятого.** Время: 15,3 ч в месяц (Kontist, DE, n=257); 75% тратят до 5 ч в месяц (ES, 2026, n=407, самоотбор). Цена: Steuerberater для фрилансера с выручкой 90 тыс. € около 2 122 € в год (DE); онлайн-gestoría медиана 39 € в месяц (ES); сервисы Accountable, Kontist, Finom, Qonto 9-60 € в месяц. Sage, 15 стран ЕС, 7 500 компаний до 250 человек: 53% нужны документы и объяснение к налоговой цифре.
- **Кешбэк.** Payback: 35 млн активных в Германии, 738 млн € баллов за 2025. Во Франции кешбэком пользуются 48%. Порталы отдают пользователю 1-5%.

Качество: сильные источники здесь Eurostat, Eurobarometer, ЕЦБ, Bundesbank, FCA, Central Bank of Ireland, годовые отчёты компаний. Опросы Worldpay, Visa, AstraRicerche, Attest, Kontist, Ten заказные или с самоотбором. Готовность почти нигде не разбита на ступени, ступень я выводил из формулировки вопроса.

---

## 2. Премиум-пакеты банков: за что платят

| Пакет | Цена в месяц | Что внутри | Источник |
|---|---|---|---|
| Revolut Metal / Ultra (ЕЭЗ) | 17,99 € / 55-60 € | Metal: страховка поездок, eSIM, подписки партнёров. Ultra: лаунжи и фаст-трек без лимита, 70% компенсации отменённых поездок до 5 000 €, около 19 подписок (ChatGPT Go, FT, Uber One, ClassPass), обмен без лимита | Revolut |
| N26 Metal | 16,90 € | страховки Allianz (поездки, телефон, покупки), 1 лаунж в год, приоритетная поддержка | N26 |
| bunq Elite | 18,99 € | страховка поездок на семью, 8 ГБ eSIM в год, 10 валютных переводов | bunq |
| Monzo Max (**UK**) | от £19 | страховки поездок и телефона, автопомощь, лаунж со скидкой | Monzo |
| Консьерж Visa Infinite / Mastercard World Elite | входит в карту | Ten Lifestyle Group: поездки, рестораны, билеты | Ten Lifestyle |

Что реально используют:

- Подписки дают 15,7% выручки Revolut; у Monzo подписчики уже 16% активных клиентов.
- Платят за счёт 21% держателей в UK (11,3 млн), хорошей ценой это считают 57% из них (FCA 2024, n=17 950).
- Консьерж в пакете есть примерно у 1% держателей, лаунж около 2% (FCA 2022, моё прочтение графика). В США консьержем пользовались 1% держателей кредиток (J.D. Power 2019).
- Ради благ премиум-картой пользуются 17%. Самое ценное: компенсация задержки рейса 55%, защита покупок и гарантия 46%, VIP-доступ к событиям 45%, страховка поездок и лаунжи по 42% (Visa, 8 стран Европы, 2022).
- **UK**: лайфстайл-бонусами пользуются чаще пары раз в год около трети владельцев (Which?, 11.2025, n>1 100).
- Ten Lifestyle: выручка £65,7 млн (FY2025), 375 тыс. активных, в первом полугодии 2026 уже 436 тыс. (+23%, за счёт цифрового канала и ИИ-ассистента). Активных около 18% базы (**оценка**: 375 тыс. / 2,1 млн). Какие запросы: **нет данных**.

Вывод: платят за поездки и партнёрские подписки, живой консьерж почти не нужен.

---

## 3. Что не взял в MVP и почему

MVP строится вокруг самой частой рутины: продукты, около 27 оплат в месяц. Остальное либо реже, либо требует другой лицензии или партнёра.

- **Кешбэк и скидки.** В программах лояльности 61% взрослых в Европе, но это пассивный бонус с покупки: человек за него не платит, деньги получает портал от магазина (до 8%). Отдельной работы для агента нет, а сравнение цен в корзине MVP уже закрывает «найти лучшую цену» (34%).
- **Скинуться и вернуть долги.** Переводы людям 2-4 раза в месяц, 68% в UK неловко просить деньги назад (Monzo 2025), Tricount разделил 16,4 млрд € за 2024. Платить за это не будут, зато это приводит новых людей. Поэтому этап 4.
- **Возвраты.** Около 0,5 раза в месяц на онлайн-покупателя (**оценка** по ibi research), примерно в 50 раз реже продуктов (27 / 0,5). Отдать агенту готовы 36% в UK (Attest 2026), платного рынка в ЕС не нашёл.
- **Поездки.** Самолётом летают около 0,5 раза в год на жителя ЕС (**оценка** по Eurostat), с ночёвкой любым транспортом около 3 раз в год ([01-frequency.md](01-frequency.md)). Бронь агенту отдали бы 7-10%. Но премиум-пакеты продают именно поездки, поэтому они в этапе 4 вместе с премиум-пакетом.
- **Налоговая декларация.** Подачу декларации без пошагового одобрения готовы отдать ИИ только 39%, сортировку расходов 64% (Sage 2026). Правила в каждой стране свои, нужен партнёр-бухгалтер. В MVP агент только откладывает налог по проценту, который задал человек; сортировка и декларация через партнёра в этапе 3.
- **Кредиты и инвестиции.** Частоту не изучал. Причина не в спросе: нужна другая лицензия, а решение агента о кредите по EU AI Act попадает в высокий риск ([03-payments-regulation.md](03-payments-regulation.md)).
- **Еда, такси, столик, билеты, врач, аптека.** Делегируют охотно (38-56%), но платит и так приложение, за удобство уже берут Uber One и Deliveroo Plus, агентские интеграции в ЕЭЗ не запущены. У аптеки и врача низкая готовность (16%) и нет денежной боли.

---

## 4. Как это связано с документом

| Этап в документе | Что входит | Какие рутины отсюда |
|---|---|---|
| MVP | свободная сумма с каждого прихода, «хватит ли», корзина со сравнением цен, счета | продукты; счета (из почты или по фото); подписки учитываются в свободной сумме, агент пишет перед списанием; налог откладывается по проценту человека |
| Этап 2. Покупки шире | магазины по API, новые товары и выгодные замены, комиссия с покупок | продукты и покупки шире |
| Этап 3. Налоги самозанятого | сортировка расходов, декларация через партнёра | рутина 13 |
| Этап 4. Шире | скинуться и вернуть долги, поездки, премиум-пакет | рутина 9, поездки, обмен в поездке (рутина 14) |

Не вошли ни в MVP, ни в этапы: отмена подписок и договоров, страховки, связь, возвраты, кешбэк, доставка еды, такси, врач, столик, подарки, аптека, билеты.

Сверка с выводом исследования: из пяти рутин, где агенту полезнее всего деньги и право платить (подписки и договоры, возвраты, налоги самозанятого, деньги в поездке, скинуться и вернуть долги), в план вошли три: налоги (этап 3), поездки и скинуться (этап 4). Подписки в MVP есть только как учёт и напоминание, без отмены. Возвраты отложены из-за частоты.

---

## Источники

1. Just Eat Takeaway, Annual Report 2024: https://filings.xbrl.org/724500FVZIBSSQ7SHI95/2024-12-31/ESEF/NL/0/724500FVZIBSSQ7SHI95-2024-12-31-0-en/reports/724500FVZIBSSQ7SHI95-2024-12-31-0-en.xhtml
2. Deliveroo, FY2024 results и AR2024: https://corporate.deliveroo.co.uk/assets/5817/4197/2802/Deliveroo_FY2024_RNS_vFINAL.pdf ; https://deliveroo.annualreport2024.com/media/vntjvoyz/deliveroo-ar2024-our-strategy.pdf
3. Worldpay, Agentic Commerce Report 2025, 7 стран, n=8 000: https://fintechistanbul.org/wp-content/uploads/2026/01/document-1.pdf
4. Worldpay, Dining and Entertainment Guide 2026, 7 стран, n=2 252: https://assets.ctfassets.net/zhwqbd2ar3b8/57ynGDM7oGIdS4N6PuLd2l/1eb26d7c66a09a5bf7b548bf41927dba/Agentic_Commerce_Report-Dining_and_Entertainment_Guide_2026.pdf
5. Sopra Steria / Cluster17, From click to agent, 02.2026, 8 стран, n=8 400: https://www.soprasteria.com/docs/librariesprovider2/sopra-steria-corporate/publications/en-soprasteria_from_click_to_agent.pdf
6. Wolt, 10 years, 10.2024: https://about.doordash.com/en-us/news/wolt-10-years-delivered
7. Eurostat, E-commerce statistics for individuals, 2025: https://ec.europa.eu/eurostat/statistics-explained/index.php?title=E-commerce_statistics_for_individuals
8. Lyft, Investor deck 04.2025; покупка FreeNow: https://s27.q4cdn.com/263799617/files/doc_downloads/2025/04/16/Investor-Deck-FINAL.pdf ; https://www.lyft.com/blog/posts/lyft-goes-global-freenow-acquisition-complete
9. Uber, Q4 и FY2025: https://investor.uber.com/news-events/news/press-release-details/2026/Uber-Announces-Results-for-Fourth-Quarter-and-Full-Year-2025/ ; звонок с инвесторами: https://www.fool.com/earnings/call-transcripts/2026/02/04/uber-uber-q4-2025-earnings-call-transcript/
10. Uber Eats в ChatGPT: https://help.uber.com/ubereats/restaurants/article/chatgpt-integration-for-eaters?nodeId=7e56650b-9482-4a55-a560-1902ba2dd70e
11. TechCrunch, ChatGPT apps, 04.2026; OpenAI, apps in ChatGPT: https://techcrunch.com/2026/04/06/how-to-use-chatgpt-apps-doordash-spotify-uber/ ; https://openai.com/index/introducing-apps-in-chatgpt/
12. Ticketmaster в ChatGPT: https://business.ticketmaster.com/ticketmaster-drives-a-new-era-of-ai-powered-event-discovery-with-app-in-chatgpt/
13. UNIC Annual Report 2025: https://www.unic-cinemas.org/fileadmin/user_upload/Publications/2025/UNIC_Annual_Report_2025.pdf
14. AstraRicerche для Amazon Alexa, ES, 2026, n>1 000: https://www.marketingnews.es/investigacion/noticia/1195103031605/mas-de-la-mitad-de-los-espanoles-probaria-un-asistente-de-ia.1.html
15. Eurostat, Healthcare activities: consultations, 2024: https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Healthcare_activities_statistics_-_consultations
16. Doctolib, Rapport d'impact 2026, FR: https://media.doctolib.com/image/upload/mkg/file/raport_d_impact_2026_FR.pdf
17. OPCO EP 2024; UNEC 2023, FR (парикмахеры): https://www.opcoep.fr/ressources/centre-ressources/branches/coiffure/evolution-attentes-clients-impacts-metiers-competences-coiffure-2023-opcoep.pdf ; https://unec.fr/wp-content/uploads/2023/11/unec-chiffres2023-vd-4.pdf
18. STADA Health Report 2026, 20 стран: https://www.presseportal.de/en/pm/13125/6308761
19. Treatwell vs Fresha, UK (данные Treatwell): https://www.treatwell.co.uk/partners/compare/treatwell-vs-fresha/
20. METRO / YouGov, DE, 01.2025, n=2 000: https://newsroom.metroag.de/en/news/representative-survey-digital-gastronomy?dt=20250221
21. Tripadvisor (TheFork), 10-K 2025: https://www.sec.gov/Archives/edgar/data/1526520/000119312526051281/trip-20251231.htm
22. Central Bank of Ireland, CP143, differential pricing: https://www.centralbank.ie/docs/default-source/publications/Consultation-Papers/cp143/differential-pricing-review---final-report-and-public-consultation.pdf
23. Bitkom 2025, DE, n=978 (возвраты): https://bitkom-research.de/news/rueckgabe-zu-kompliziert-haelfte-der-online-shopper-behaelt-produkte
24. ibi research, Consumer Report, DE: https://ibi.de/assets/presse/ibi-consumer-report.pdf
25. Attest, UK, отчёт 11.2026 (выборка в пересказе не указана): https://theintermediary.co.uk/2026/11/75-of-adults-would-let-ai-handle-money-saving-tasks-study-finds/
26. vzbv о Fitness Check Еврокомиссии, 2025: https://www.vzbv.de/sites/default/files/2025-10/25-10-23_vzbv_Positionspapier_Verbraucherrecht_digital_fair.pdf
27. OMR о Aboalarm и Volders: https://omr.com/de/daily/aboalarm-volders-kuendigungsservice
28. Rocket Money (США): https://help.rocketmoney.com/en/articles/9744474-bill-negotiation-charge-explained
29. Revolut, подписки; FinTech Insights 2025: https://help.revolut.com/help/card-payments-withdrawals/subscriptions/ ; https://www.fintechinsights.io/blog/how-digital-banks-handle-subscription-management-in-2025-an-overview
30. Visa / forsa, DE, 05.2025, n≈1 000: https://www.visa.de/uber-visa/newsroom/press-releases.3398517.html
31. Sirius Campus, DE, n=2 048 (автострахование): https://www.siriuscampus.de/kfz-versicherungsmarkt-rund-17-mio-vertraege-wechseln-im-jahresendgeschaeft-die-vertraege/
32. FCA GI value measures 2025 (сводка сторонним сайтом): https://compliancemonitoring.co.uk/data/gi-value-measures
33. Guidewire, UK/FR/DE/ES, 2026, n=4 004: https://www.guidewire.com/about/press-center/european-insurance-consumer-survey ; Insurity (США): https://www.insurancebusinessmag.com/us/news/technology/few-insurers-successfully-scale-ai-report-finds-574276.aspx
34. Special Eurobarometer 560, 2025, n=26 354: https://euagenda.eu/publications/download/826159
35. Ofcom 2025, UK, n=2 345: https://www.ofcom.org.uk/siteassets/resources/documents/research-and-data/multi-sector/pricing/2025/pricing-and-consumer-engagement-report.pdf?v=413104
36. Capgemini, From hype to habit, 12.2025, глоб., n=9 500: https://www.capgemini.com/wp-content/uploads/2025/12/Research-brief_From-hype-to-habit.pdf
37. bunq, Tricount 2024: https://press.bunq.com/releases/246589-from-roommates-to-road-trips-tricount-tallies-16-4-billion-shared-in-2024
38. Monzo Split, UK, 2025: https://ffnews.com/news/monzo-aims-to-put-over-3-billion-back-in-brits-pockets-with-monzo-split-a-free-feature-that-removes-the-hassle-of-shared-expenses
39. HDE, Рождество 2026: https://einzelhandel.de/images/presse/weihnachten/2026/PM-Weihnachtsgeschaeft.pdf
40. AMI, цветы 2022, DE: https://www.derdeutschegartenbau.de/wp-content/uploads/2023/10/2023_07_17_AMI_Markt_Studie_-_Warenstrom_2022_Blumen_Zierpflanzen_Gehoelze.pdf
41. IPM Essen 2026, Marktbericht: https://static.messe-essen-digitalmedia.de/uploads/E501/presstexts/03_ipm-essen-2026-marktbericht.pdf
42. Eurostat isoc_ec_ibgs, 2024: https://ec.europa.eu/eurostat/databrowser/view/isoc_ec_ibgs/default/table?lang=en
43. Redcare, Annual Report 2025: https://financialfilings.com/filings/shop-apotheke-europe-nv/annual-report/2026/32981674/
44. Kontist, DE, n=257: https://kontist.com/buerokratie-aufwand-selbstaendige/
45. Remote Work Europe, ES, 09.2026, n=407: https://remoteworkeurope.eu/research/state-of-freelancing-spain-2026/
46. taktwert, расчёт по StBVV, DE, 2026: https://taktwert.de/gebuehren/stbvv/selbststaendige
47. GestOK, ES, 11.2026: https://gestok.es/comparativas/cuanto-cuesta-una-gestoria
48. Sage / Strand Partners, 15 стран ЕС, 2026, n=7 500: https://www.sage.com/en-gb/-/media/files/company/documents/pdf/digital-newsroom/closing-the-confidence-gap.pdf
49. Accountable, Kontist, Qonto: https://www.accountable.de/en/pricing/ ; https://kontist.com/en/compare/kontist-vs-holvi/ ; https://qonto.com/en/press
50. Bundesbank, Zahlungsverhalten 2023, n=5 698: https://www.bundesbank.de/resource/blob/934896/baf033fe09b99943024c42f61f620d9c/472B63F073F071307366337C94F8C870/zahlungsverhalten-in-deutschland-2023-data.pdf
51. BEUC, DCC, 2017: https://www.beuc.eu/sites/default/files/publications/beuc-x-2017-118_dynamic_currency_conversion_position_paper.pdf
52. Wise через HLN, BE, 2025; InsureandGo, UK, n=1 500: https://www.hln.be/mijn-geld/belgen-verliezen-jaarlijks-miljoenen-aan-verborgen-kosten-op-vakantie-hoe-voorkom-je-dat~aa716be9/ ; https://www.insureandgo.com/blog/holiday-payment-mistakes-abroad/
53. Payback, facts and figures: https://www.payback.group/en/group/payback/facts-and-figures
54. Mando / YouGov, лояльность в Европе: https://www.osservatoriofedelta.unipr.it/workspace/uploads/mando-connect-understanding-loyalty-in-europe.pdf
55. Ipsos для Rakuten, FR, 2024, n=2 500: https://global.rakuten.com/corp/news/press/2024/0625_01.html
56. Atolls, кешбэк-порталы: https://atolls.com/wp-content/uploads/2024/11/Beyond-Discounts-How-Cashback-Sites-Drive-Incremental-Value.pdf
57. Revolut, тарифы ЕЭЗ; Annual Report 2025: https://www.revolut.com/en-EE/our-pricing-plans/ ; https://www.revolut.com/en-IE/ultra-plan/ ; https://assets.revolut.com/pdf/annualreport2025.pdf
58. N26 Metal: https://n26.com/en-eu/metal
59. bunq, pricing sheet: https://www.bunq.com/documents/pricing-sheet
60. Monzo Annual Report 2026; Monzo Max: https://monzo.com/annual-report/2026/Monzo-Annual-Report-2026.pdf ; https://monzo.com/current-account/max
61. FCA Financial Lives 2024, UK, n=17 950: https://www.fca.org.uk/publication/financial-lives/fls-2024-retail-banking.pdf ; FCA 2022: https://www.fca.org.uk/publication/financial-lives/fls-2022-retail-banking-savings-payments.pdf
62. Which?, UK, 11.2025: https://www.which.co.uk/news/article/are-you-getting-the-most-of-your-banking-perks-acd5z2N0jaQ8
63. Visa / Ipsos, Premium products, 8 стран Европы, 2022: https://www.visa.co.uk/content/dam/VCOM/regional/ve/unitedkingdom/PDF/product/visa-premium-products-whitepaper.pdf
64. Ten Lifestyle Group, FY2025 и H1 2026: https://tenlifestylegroup.com/wp-content/uploads/2025/11/TENG-full-year-2025-results-announcement.pdf ; https://tenlifestylegroup.com/wp-content/uploads/2026/04/TENG-Interim-Report-H1-2026.pdf ; J.D. Power через Yahoo: https://www.yahoo.com/news/valuable-credit-card-concierge-services-140000336.html
