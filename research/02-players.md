# 02. Кто уже делает агента для покупок и рутины (на 09.12.2026)

Только открытые источники. Пометки: «только США», «бета», «по пресс-релизу, не проверено», «нет данных».

## Коротко

1. Muse это Meta Muse. С 07.12.2026 он уже работает в ЕС, бесплатно. Покупки у него главный сценарий, 10+ млн пользователей в США и Канаде.
2. «Корзина в пределах бюджета» уже есть, но только в Великобритании (Muse + Sainsbury's с 24.11.2026), и бюджет человек вводит руками. С остатком на счёте его никто не связывает.
3. Instinct и Hark Pro про ЕС молчат или пускают по инвайтам: это сильные продукты для США, на рынке ЕС их пока нет.
4. Покупку за человека у общих ассистентов в ЕС почти нигде не включили: ChatGPT Wallet и Instant Buy в Perplexity работают только в США, Gemini Spark в ЕЭЗ нет. Корзину собирают многие, а платит пока человек сам.
5. Продуктовые сети ЕС собирают корзину по рецепту или чату (Carrefour в ChatGPT, Knuspr, пилот Tesco). Оплачивать и заказывать за человека они агенту не дают, Albert Heijn прямо от этого отказывается.
6. Связку «знает остаток + сам покупает» в ЕС пока никто не запустил. Perplexity видит счёт, но не покупает. Muse покупает, но счёта не видит. Ближе всех Revolut: у него свой счёт и Revolut Pay для агентов с лимитом, но покупки в AIR пока только объявлены.
7. Свободное место: связка «знаю реальные деньги + покупаю». Итог в документе: агент сам собирает корзину со сравнением цен, отвечает «хватит ли» до оплаты и платит картой re:verse после подтверждения; магазины по API на этапе 2.

## Таблица игроков

| Кто | Что делает в покупках | ЕС | Какие данные берёт | Деньги (модель) | Источник |
|---|---|---|---|---|---|
| Meta Muse | Ищет, сравнивает, собирает корзину, платит после подтверждения; в UK повторяет обычный заказ и собирает корзину под лимит (Sainsbury's) | Да, с 07.12.2026, партнёры в ЕС не названы | Instagram, почта и календарь (провайдеры не названы), сохранённые рилсы | Бесплатно, подписка для активных; Meta планирует брать процент с покупок | TNW 07.12.2026, TechCrunch 21.10.2026, Grocery Trade News 25.11.2026 |
| Instinct | Заказы онлайн, в том числе продукты, возвраты, бронь, звонки (Concierge, ранний доступ), свой email у агента | Неясно: форма регистрации принимает номера большинства стран ЕС (один источник), вход по инвайту | Почта, календарь, мессенджеры, геолокация, логины через 1Password, оплата через Stripe | Бесплатно в бете, цен нет | TechCrunch 09.09 и 17.09.2026, Built In 21.10.2026 |
| Hark Pro | Покупает продукты, платит счета, отменяет сервисы, планирует поездки, работает в браузере за человека | Нет данных, компания не говорит | Почта, календарь, диск, карты | Бесплатно, $20 и $100 в месяц за больший лимит | TechCrunch 06.10.2026, TNW 06.10.2026 |
| ChatGPT (dots, Wallet) | dots следят за ценой, оформляют возврат; покупки только через ChatGPT Wallet | dots в ЕС с 02.12.2026 (Plus), покупки только США | Логины через 1Password, коннекторы | Подписка Plus/Pro | TNW 02.12.2026 |
| ChatGPT Instant Checkout | Оплата в чате у мерчанта; в марте 2026 OpenAI отдала оформление заказа самим мерчантам | Нет | Нет данных | Комиссия мерчанта | TechCrunch 24.03.2026, Modern Retail 27.03.2026 |
| Perplexity | Instant Buy через PayPal; Personal CFO по банковским данным через Plaid | Покупки нет (только США); Personal CFO да, 17 стран, только чтение | Банковские счета (только чтение) | Нет данных | Plaid 12.11.2026, PayPal 11.2025 |
| Google (Gemini Spark, оформление заказа в AI Mode) | Агент для дел в Chrome, бронь, оплата после подтверждения | Нет: Spark не работает в ЕЭЗ, UK, Швейцарии | Chrome, сохранённые пароли, аккаунты | Подписка AI Pro/Ultra | TNW 09.09.2026, ppc.land |
| Amazon (Alexa+, Alexa for Shopping, Auto Buy, Buy for Me) | Корзина из прошлых заказов, автопокупка при падении цены (США), покупка на чужих сайтах (США) | Alexa+ в UK, DE, AT; в UK корзину собирает, но без автопокупки; Buy for Me в ЕС нет | История заказов Amazon | Prime / Alexa+ €22.99 в месяц без Prime (DE) | Amazon, Shopappy 11.11.2026, Techlicious 05.2026 |
| Instacart | Cart Assistant собирает корзину по чату или фото списка; приложение в ChatGPT с оплатой; коннектор в Muse | Нет (США, Канада) | История заказов | Комиссия, реклама | Instacart, PYMNTS 2026 |
| Carrefour | Корзина и меню в ChatGPT, оплата на сайте Carrefour | Да (FR с 26.03.2026, BE с осени 2026) | Аккаунт Carrefour | Свой магазин | Connexion France, RetailDetail |
| Albert Heijn (Steijn) | Сейчас помощник по готовке; в планах заказ, слот доставки и оплата в чате, без автономного заказа | Да (NL), заказ в планах | История заказов (в планах) | Свой магазин | Twinkle 09.10.2026 |
| Tesco | Пилот: меню, затем корзина из истории покупок | UK, пилот | История покупок, Clubcard | Свой магазин | Retail Gazette / Grocery Gazette 09.04.2026 |
| Knuspr (Rohlik) | Maia собирает корзину из чата и фото чека | Да (DE) | Чеки, история | Свой магазин | Lebensmittel Praxis 27.01.2026 |
| dm | Сейчас только поиск товаров для чужих агентов (MCP); свой агент с 2027 | DE, позже | Нет данных | Свой магазин | Dr. Web 10.10.2026 |
| Revolut (AIR, Revolut Pay) | AIR: траты, подписки, карты, eSIM; покупки объявлены; Revolut Pay принимает платежи агентов по мандату с лимитом | Да: AIR в ЕЭЗ с 01.09.2026; агентские платежи UK и ЕЭЗ | Только свои данные клиента | Подписки и комиссии банка | Sifted 09.10.2026, TechTimes 13.10.2026 |
| Klarna (AI-assistant) | Находит и покупает, возвраты, бронь, письма, «платишь после доставки» | Нет данных по странам, список ожидания | Нет данных | BNPL, мерчанты | Business Wire 17.11.2026 |
| bunq Finn | Поддержка, разбор чеков и счетов, подготовка платежа | Да | Счёт bunq | Подписка bunq | bunq, FF News 12.2025 |
| Monzo, N26 | Покупок нет: Monzo тестирует помощника по накоплениям в песочнице FCA, у N26 модуль AI-инсайтов | Monzo UK, N26 ЕС | Счёт | Банк | Monzo blog 09.2026, N26 support |
| Cleo Autopilot | Двигает деньги к целям; переговоры о счетах только в планах | Нет (США, список ожидания) | Счёт | Подписка, кэш-аванс | Cleo, 05.02.2026 |
| PayPal | Инфраструктура для мерчантов (Store Sync, Agent Ready); Instant Buy в Perplexity | Store Sync только США | Нет данных | Комиссия | PayPal developer docs 2026 |

## 1. Instinct, Hark Pro, Muse

### Meta Muse
- Что это. Личный агент Meta, запущен 08.09.2026 в США, работает на модели Muse Spark. Каналы: своё приложение, веб, WhatsApp. У каждого Muse своя виртуальная машина в облаке. [Techlicious 09.09.2026], [TNW 07.12.2026]
- Покупки. Ищет товар, проходит оформление заказа и ждёт подтверждения перед оплатой. Превращает сохранённый в Instagram рецепт в список покупок. Оплата идёт через Link (Stripe): агенту выдаётся отдельная цифровая версия карты, Meta не видит ни пароли, ни данные карты. В UK также работает Shop Pay, PayPal обещан. [Fortune 11.09.2026], [Retail Insight Network 24.11.2026]
- Продукты и бюджет (UK, с 24.11.2026). Партнёры: Sainsbury's, Ocado, M&S, Argos, ASOS, Currys, JD Sports и др. У Sainsbury's можно задать лимит трат, идеи блюд и ограничения по питанию, агент собирает корзину по текущим ценам, со скидками Nectar и Aldi Price Match. Заказ при этом остаётся заказом Sainsbury's, и оформляет его магазин. С подключённым аккаунтом Muse может «повторить обычный заказ». У Ocado агент сам ходит по сайту. [Grocery Trade News 25.11.2026], [Retail Insight Network 24.11.2026], [Retail Tech Innovation Hub 25.11.2026]
- Важно: лимит человек вводит сам, к остатку на счёте он не привязан (по описанию, вывод).
- США: Instacart подключён как коннектор, корзина из чата по ~100 тыс. магазинов. [MMR 28.09.2026]
- Европа. С 07.12.2026 Muse доступен в ЕС всем от 18 лет: iOS, Android, веб, WhatsApp. Местных партнёров Meta не назвала, страну оплаты тоже. Покупку каждый раз подтверждает человек. [TNW 07.12.2026], [ppc.land 07.12.2026]
- Деньги. Бесплатно для большинства, подписка для активных. Meta планирует брать процент с покупок. Цены не опубликованы. [TechCrunch 21.10.2026]
- Цифры. 10+ млн пользователей (США и Канада), около 25% пользуются каждый день, покупки главный сценарий. Больше четверти «вовлечённых покупателей» тратили в среднем свыше $200 (сюда входят и поездки). [TechCrunch 21.10.2026]
- Данные. Instagram, почта и календарь (провайдеры не названы). Доступ выбирает человек, его можно отключить. Meta обещает не передавать данные Muse в рекламу. [ppc.land 07.12.2026], [Fortune 11.09.2026]
- Почему «вау»: агент сам проходит оформление заказа у реальных магазинов, можно писать в WhatsApp, корзину он собирает из рецепта или под лимит.
- Жалобы и риски. Amazon с 20.09.2026 блокирует покупки через Muse: агент не называет себя ИИ и, по данным GeekWire, хранит логины. Сообщали о неудачных заказах и путанице между разговорами (видели только заголовки, детали не проверены). По опросу Vogue Business, лишь 31% готовы отдать покупки агенту, 72% не дали бы ему данные карты. [GeekWire 2026], [Fortune 11.09.2026], [Crypto Briefing], [Root Nation]

### Instinct
- Что это. Ассистент, с которым общаются сообщениями и звонками (WhatsApp, текст). Основатель Noah Shinn. В августе 2026 компания привлекла $350 млн при оценке $2,5 млрд, к концу сентября оценка, по данным Built In, выросла до $10 млрд. [TechCrunch 17.09.2026], [Built In 21.10.2026]
- Покупки и рутина. Заказывает онлайн, в том числе продукты, следит за доставкой, бронирует, оформляет возвраты: достаточно переслать агенту подтверждение заказа. С августа покупает через Stripe, с 1Password сам входит в аккаунты. [TechCrunch 09.09.2026], [Built In]
- Свой email у агента (с 08.09.2026). Агент сам регистрируется в сервисах, пишет компаниям, следит за ответами. Concierge звонит за человека (бронь там, где нет онлайн-записи, лист ожидания у стоматолога, спор по счёту за кабельное), ранний доступ. [TechCrunch 09.09 и 17.09.2026]
- Данные. Почта, календарь, мессенджеры, геолокация, учётные данные. [Built In]
- Деньги. Бесплатно в бете, цен нет. Появились «подобранные рекомендации», возможно, это будущая партнёрская модель (не подтверждено). [Built In]
- Доступ. Только по инвайту или из списка ожидания. 06.10.2026 форма принимала номера из 83 стран, в том числе большинства стран ЕС (по одному источнику, не проверено). [usecarly.com]
- Жалобы. Агент действовал без спроса (отправлял письма, входил в аккаунты), поддавался на фишинг. Были претензии к условиям использования: по ним сервис назначается агентом человека с правом заключать сделки. [Built In], [aisuperior / eesel, пересказ]

### Hark Pro
- Что это. Выпущен 06.10.2026, компания Hark (Brett Adcock). В мае 2026 Hark привлёк $700 млн при оценке $6 млрд. Работает в вебе, iOS и Android, в 2027 обещано своё устройство. [TechCrunch 06.10.2026], [TNW 06.10.2026]
- Покупки и рутина. Покупает продукты, платит счета, пополняет школьную карту ребёнка, бронирует машину. Кнопки действий: «оплатить счёт», «отменить сервис». Из почты сам замечает, что рейс куплен, а отеля нет. Ведёт до шести браузеров одновременно, человек видит, что делает агент. [TNW 06.10.2026], [TechCrunch 06.10.2026]
- Данные. Почта, календарь, диск, карты. Карты и пароли хранятся в зашифрованном хранилище. [TechCrunch], [TNW]
- Деньги. Бесплатно, все функции в каждом тарифе; $20 в месяц даёт вдвое больше лимитов, $100 в 10 раз больше. [cryptobriefing, layer3labs, пересказ страницы цен]
- Европа: нет данных, Hark планы не раскрывает. [TNW 06.10.2026]
- Отзывы: на момент поиска не нашли. Позиционирование: «не продаём рекламу и данные».

## 2. Общие ассистенты: что работает в ЕС

- ChatGPT. Instant Checkout (с 09.2025, только США) в марте 2026 фактически свернули: мерчантам вернули их собственное оформление заказа, продаж он не дал. [TechCrunch 24.03.2026], [Modern Retail 27.03.2026] Агенты dots с 02.12.2026 доступны в ЕЭЗ, UK и Швейцарии (Plus и выше, раскатка постепенная). Но покупки идут только через ChatGPT Wallet, а он есть только в США; каждую покупку нужно подтверждать. Партнёры: Instacart, OpenTable. [TNW 02.12.2026] Instacart в ChatGPT позволяет оплатить в чате (США, с 08.12.2025). [Instacart]
- Perplexity. Instant Buy через PayPal работает только в США. [PayPal 11.2025] В ЕС с 12.11.2026 есть Personal CFO: через Plaid подключаются счета в 17 странах (FR, DE, ES, IT, IE, PL, NL и др.), доступ только на чтение, можно спросить, когда остаток упадёт ниже €500. Платежей нет. [Plaid 12.11.2026]
- Google. Gemini Spark (агент для дел в Chrome) не работает в ЕЭЗ, UK, Швейцарии, причины не названы. Оформление заказа в AI Mode и Gemini: США, условия расширены на UK, Канаду и Австралию, по Европе сроков нет. [TNW 09.09.2026], [ppc.land]
- Amazon. Alexa+ вышла в UK (19.03.2026), в DE и AT (07.05.2026), без Prime стоит €22.99 в месяц (DE). В UK 11.11.2026 запустили Alexa for Shopping: корзина из прошлых заказов, а оплату подтверждает человек. Автопокупки, ценовых алертов и Buy for Me в UK нет. Auto Buy (покупка при падении цены) работает только в США. [TechCrunch 19.03.2026], [Shopappy 11.11.2026], [Techlicious 05.2026]
- Meta: см. раздел 1, Muse работает в ЕС.
- Рынок. По данным Bain, агенты пока дают 0,4% онлайн-заказов. [TNW 02.12.2026]

## 3. Продуктовые сети и доставка

| Кто | ИИ-агент | Автозаказ или повтор корзины | Оплата агентом | Цифры |
|---|---|---|---|---|
| Instacart (США) | Cart Assistant: корзина из чата или фото списка; ChatGPT, Muse | Повтор товаров из прошлых заказов | В ChatGPT да | Около 25% клиентов в США к 1 кв. 2026 (пересказ Sacra); корзины с ассистентом больше средней ($113) [Instacart, PYMNTS] |
| Ocado (UK) | Коннектор в Muse с 24.11.2026; ИИ дособирает заказ из истории | Через Muse «обычный заказ» | Через Muse, с подтверждением | Нет данных |
| Sainsbury's (UK) | Через Muse: корзина под лимит, со скидками Nectar и Aldi Price Match | Да, через Muse | Оформление на стороне магазина | Нет данных |
| Tesco (UK) | Пилот: меню, затем корзина из истории; 280 тыс. сотрудников получили доступ первыми | Нет данных | Нет | Статус для клиентов неясен [Grocery Gazette 09.04.2026] |
| Carrefour (FR, BE) | Корзина и меню в ChatGPT (FR с 26.03.2026), в BE с партнёром Mealz.ai | Нет данных | Нет, оплата на сайте | Нет данных |
| Albert Heijn (NL) | Steijn: сейчас помощник по готовке; ChatGPT ведёт в приложение AH (11.2026) | В планах: прогноз списка по прошлым заказам | В планах, без автономного заказа | Нет данных по Steijn [Twinkle 09.10.2026] |
| Picnic (NL, DE, FR) | Своего ассистента для клиентов не нашли; есть ML-рекомендации «следующей корзины» (2024) | Повторяющиеся заказы есть, без ИИ (пересказ) | Нет | Нет данных |
| Rewe, Penny (DE) | Агентов для клиентов не нашли; агент для сотрудников, тест умных тележек | Нет | Нет | Нет данных |
| Lidl Plus | Ассистента для покупателей нет; ИИ работает в поддержке (Aleph Alpha) | Нет | Нет | Нет данных |
| Knuspr (DE) | Maia: корзина из чата, фото чека, жалобы и возвраты | Нет данных | Нет | 3 региона DE [Lebensmittel Praxis 27.01.2026] |
| dm (DE) | MCP для чужих агентов (только поиск); свой агент со списками с 2027, потом корзина и покупка | В планах | В планах | Нет |
| Flink, Getir | Агентов не нашли; Getir в Турции запустил «готовую корзину» (10.2025) | Нет данных | Нет | Нет данных |

Вывод по разделу: ритейлеры ЕС отдают агенту сборку корзины, но не оплату. Свой агент у них живёт внутри собственного магазина. Внешних агентов (ChatGPT, Muse) они пускают, а оформление заказа оставляют себе.

## 4. Банки и финтех

- Revolut. AIR вышел 09.04.2026 в UK, с 01.09.2026 раскатывается по Европе (IE, RO, NL, BE, IT, FR и др.). Умеет разбирать траты, управлять подписками, замораживать карты, покупать eSIM. [Revolut], [The Paypers], [Banken.nl] Покупки в AIR объявлены: человек говорит, что купить, агент сам обходит магазины и платит сохранённой картой (Sifted 09.10.2026; подробности по пересказу, дата запуска неизвестна). Revolut Pay с января 2026 принимает платежи агентов по протоколу AP2: человек выдаёт мандат с потолком трат, категориями магазинов и сроком, агент за них выйти не может. Работает в UK и ЕЭЗ (по TechTimes 13.10.2026, «работает в проде»; не проверено).
- Klarna. AI-assistant (17.11.2026): находит и покупает, «платишь после доставки», возвраты, бронь, черновики писем, напоминания о днях рождения. Каналы: WhatsApp, iMessage, приложение. Пока это список ожидания и небольшая группа ранних пользователей, страны не названы (по пресс-релизу, не проверено). Отдельно с 20.05.2026 есть приложение Klarna в ChatGPT: поиск товара, а покупка на сайте мерчанта. [Business Wire 17.11.2026], [Digital Commerce 360 20.05.2026]
- bunq Finn. Поддержка на 38 языках, распознаёт чеки и счета, сам заполняет платёж. Покупок за человека нет. [bunq 12.2025, FF News]
- Monzo: помощник по накоплениям проходит тест в программе FCA AI Live Testing (09.2026), покупок нет. [Monzo blog] N26: только модуль AI-инсайтов. [N26 support] Starling (UK): Starling Assistant для финансов, о покупках не сообщалось. [TNW 20.03.2026]
- PayPal. Инфраструктура для мерчантов: Store Sync только для США, Agent Ready. Своего агента-покупателя для ЕС нет. [PayPal developer 2026]
- Cleo. Autopilot двигает деньги к целям; переговоры по счетам в планах на 2026. Только США, список ожидания. [Cleo 05.02.2026]
- Платёжные сети в ЕС. Mastercard: все эмитенты Mastercard в Европе подключены к Agent Pay на уровне сети (06.2026), живые платежи прошли около 30 банков, в том числе N26, Santander, ING. [Mastercard 02.06.2026] Visa Agentic Ready (с 17.03.2026, больше 40 эмитентов в Европе): эмитент может ограничить, сколько и на что тратит агент. [Visa, PYMNTS]

Корзина в пределах бюджета у банков и финтеха: в продукте нет ни у кого. Ближе всех мандат Revolut Pay с потолком трат, но это лимит на платёж, а не корзина.

## 5. Итог

### Где пусто в Европе
- Нет агента, который знает реальный остаток и с ним собирает корзину. Лимит в Muse + Sainsbury's человек вводит сам, Perplexity CFO только читает счёт, Revolut AIR пока не покупает.
- Нет повторного заказа продуктов, привязанного к поступлению денег («пришла оплата от клиента, можно заказать обычную корзину»). Повтор обычного заказа есть только в Muse и только в UK.
- Покупки общих агентов в ЕС ещё не работают: ChatGPT Wallet и Google есть только в США, Muse пришёл в ЕС 07.12 без названных партнёров. В ЕС окно примерно на полгода-год (оценка, не факт).
- Ритейлеры ЕС (AH, Carrefour, dm) оплату агенту не отдают, но открывают корзину внешним ассистентам через ChatGPT и MCP.

### Что реально сделать надстройке над банком (без магазина и лицензии)
Вывод по найденному, на людях не проверялся.
1. «Хватит ли» до оплаты чужого агента. Когда Muse, dots или магазин собрали корзину, наш агент сверяет её с деньгами до следующего прихода и отвечает «да / нет / вот что убрать». Свой магазин для этого не нужен.
2. Бюджет на корзину из реальных денег. После прихода денег агент сам считает сумму на продукты на неделю и передаёт её как лимит (в Muse у Sainsbury's лимит уже вводят текстом).
3. Отдельная карта агента с лимитом через банк-партнёр. В ЕС это делают Mastercard Agent Pay и Visa Agentic Ready на стороне эмитента. Если партнёр-эмитент подключён (все эмитенты Mastercard в Европе подключены на уровне сети), надстройка может выпустить токен или виртуальную карту под покупки агента с потолком и сроком. Подключение надо уточнить у партнёра.
4. Повтор корзины по событию «пришли деньги». Агент пишет первым («пришло €2 400, обычная корзина Picnic на €85 укладывается, заказать?»), а сам заказ идёт через партнёра (Muse, ChatGPT, Instacart-подобные коннекторы) или ссылкой в корзину магазина.
5. Итог в документе: агент сам собирает корзину и сравнивает цены (модели это уже умеют), покупает там, где у человека есть аккаунт, и платит картой re:verse после «да». Риск блокировки сайтами (Amazon и Muse) закрываем на этапе 2: магазины по API. Свой каталог и консьерж-услуги не делаем. Риски подробно: [08-competitors-risks.md](08-competitors-risks.md).

### У кого есть связка «деньги + покупка»
| Кто | Знает остаток | Сам покупает | В ЕС |
|---|---|---|---|
| Revolut (AIR + Revolut Pay) | Да, свой счёт | Объявлено (AIR); рельса для агентов есть | Да, но покупки в AIR не запущены |
| Klarna AI-assistant | Частично (свой кредитный лимит, не банковский счёт) | Да, по пресс-релизу | Страны не названы, список ожидания |
| Meta Muse | Нет | Да | Да, с 07.12.2026 |
| Perplexity | Да (Plaid, только чтение) | Только США | Чтение да, покупка нет |
| Hark Pro | Карты подключены, остатка нет | Да | Нет данных |
| Cleo | Да | Нет (двигает деньги, не покупает) | Нет |

Связку «агент знает остаток и сам покупает» в ЕС сейчас никто не довёл до продукта. Ближе всех Revolut.

## Источники

Instinct
- TechCrunch, 09.09.2026: https://techcrunch.com/2026/09/09/viral-ai-assistant-instinct-now-has-its-own-email-address/
- TechCrunch, 17.09.2026: https://techcrunch.com/2026/09/17/rival-ai-agents-instinct-and-metas-muse-both-add-the-ability-to-make-calls/
- Built In, 21.10.2026: https://builtin.com/articles/instinct-ai
- usecarly.com (страны в форме регистрации, один источник): https://www.usecarly.com/blog/instinct-invite-code/

Hark Pro
- TechCrunch, 06.10.2026: https://techcrunch.com/2026/10/06/hark-releases-an-ai-personal-assistant-with-a-focus-on-privacy/
- TNW, 06.10.2026: https://thenextweb.com/news/hark-pro-agent-hardware-europe
- Crypto Briefing (цены): https://cryptobriefing.com/hark-launches-proactive-ai-app-hark-pro/
- Layer3 Labs, 11.10.2026 (цены): https://www.layer3labs.io/guides/hark-pro-pricing

Meta Muse
- Techlicious, 09.09.2026: https://www.techlicious.com/blog/meta-launches-muse-your-ai-gent-and-personal-shopper/
- Fortune, 11.09.2026: https://fortune.com/2026/09/11/meta-muse-ai-shopping-agent-consumer-trust/
- GeekWire (блок Amazon), 2026: https://www.geekwire.com/2026/AMAZON-BLOCKS-METAS-MUSE-AI-ASSISTANT-IN-NEW-STANDOFF-OVER-AGENTIC-SHOPPING/
- Mass Market Retailers, 28.09.2026 (Instacart): https://massmarketretailers.com/instacart-brings-grocery-shopping-to-metas-muse/
- TechCrunch, 21.10.2026 (10 млн): https://techcrunch.com/2026/10/21/meta-says-muse-has-over-10m-users-with-shopping-a-top-activity/
- Retail Insight Network, 24.11.2026 (UK): https://retail-insight-network.com/news/meta-muse-ai-agent-uk-retail-partners
- Retail Tech Innovation Hub, 25.11.2026 (Ocado): https://retailtechinnovationhub.com/category/ai/ocado-retail-lines-up-alongside-uk-launch-partners-like-sainsburys-as-meta-muse-ai-product-goes-live
- Grocery Trade News, 25.11.2026 (Sainsbury's, лимит): https://www.grocerytradenews.com/?p=13868
- Channel Insider, 25.11.2026: https://www.channelinsider.com/ai/news-meta-muse-uk-launch-retail-partners-emea/
- TNW, 07.12.2026 (ЕС): https://thenextweb.com/news/meta-muse-ai-agent-eu-launch
- ppc.land, 07.12.2026 (ЕС): https://ppc.land/metas-muse-reaches-the-eu-with-no-named-partners-after-15-in-the-uk/
- Crypto Briefing (сбои): https://cryptobriefing.com/meta-muse-ai-shopping-agents-struggle/
- Root Nation (путаница разговоров): https://root-nation.com/en/news-en/it-news-en/en-meta-s-ai-agent-muse-is-mixing-up-conversations-and-could-be-exposing-private-data/

Общие ассистенты
- TNW, 02.12.2026 (dots в Европе, Wallet только США): https://thenextweb.com/news/openai-dots-chatgpt-plus-worldwide-europe-wallet
- TechCrunch, 24.03.2026 (Instant Checkout): https://techcrunch.com/2026/03/24/openais-plans-to-make-chatgpt-more-like-amazon-arent-going-so-well
- Modern Retail, 27.03.2026: https://www.modernretail.co/technology/what-went-wrong-with-chatgpts-instant-checkout/
- Plaid, 12.11.2026 (Perplexity в Европе): https://plaid.com/en-eu/blog/perplexity-personal-cfo-europe/
- PayPal, 11.2025 (Instant Buy): https://newsroom.paypal-corp.com/2025-11-PayPal-Launches-Agentic-Shopping-with-Perplexity
- TNW, 09.09.2026 (Gemini Spark не в Европе): https://thenextweb.com/news/gemini-spark-not-in-europe
- ppc.land (оформление заказа Google: UK, CA, AU): https://ppc.land/google-adds-the-uk-canada-and-australia-to-its-ai-checkout-terms/
- TechCrunch, 19.03.2026 (Alexa+ UK): https://techcrunch.com/2026/03/19/amazon-brings-alexa-to-the-uk
- Amazon (Alexa+ международный запуск): https://aboutamazon.com/news/devices/alexa-plus-international-launch
- Shopappy, 11.11.2026 (Alexa for Shopping UK): https://shopappy.com/ecommerce/amazon/alexa-for-shopping-uk-launch-amazon
- Techlicious, 05.2026 (Auto Buy): https://www.techlicious.com/blog/alexa-for-shopping-price-tracking-auto-buy/

Продуктовые
- Instacart (Cart Assistant): https://company.instacart.com/blog/instacarts-ai-assistant-powered-by-14-years-of-grocery-expertise
- PYMNTS 2026 (Instacart, размер корзины): https://www.pymnts.com/news/artificial-intelligence/2026/instacart-reports-agentic-ai-assistant-drives-bigger-grocery-orders/
- Instacart в ChatGPT, 12.2025: https://company.instacart.com/pressreleases/instacart-app-launches-in-openai-chatgpt
- Connexion France (Carrefour в ChatGPT): https://www.connexionfrance.com/a/781130
- RetailDetail (Carrefour Belgium): https://www.retaildetail.eu/news/food/carrefour-brings-ai-shopping-assistant-to-belgium/
- Twinkle, 09.10.2026 (Albert Heijn Steijn): https://twinklemagazine.nl/2026/10/albert-heijn-wil-boodschappen-laten-bestellen-via-ai-assistent-steijn/
- Twinkle, 11.2026 (AH и ChatGPT): https://twinklemagazine.nl/2026/11/albert-heijn-opent-met-chatgpt-nieuw-digitaal-kanaal/
- Grocery Gazette, 09.04.2026 (Tesco): https://www.grocerygazette.co.uk/2026/04/09/tesco-trials-ai-shopping-assistant-with-280000-colleagues-ahead-of-customer-rollout/
- Lebensmittel Praxis, 27.01.2026 (Knuspr Maia): https://lebensmittelpraxis.de/handel-aktuell/47422-online-supermarkt-knuspr-startet-ki-assistenten-fuer-den-lebensmitteleinkauf.html
- Dr. Web, 10.10.2026 (dm): https://www.drweb.de/dm-ki-einkaufsagent-app-mitgedacht/
- Picnic (ML-рекомендации): https://jobs.picnic.app/blogs/recommendations-from-the-modern-milkman
- Lebensmittel Zeitung (Lidl, агент в поддержке): https://www.lebensmittelzeitung.net/tech-logistik/nachrichten/schwarz-gruppe-lidl-setzt-neuen-ki-assistenten-ein-180404
- tech.az (Getir «готовая корзина», 10.2025): https://tech.az/en/posts/getir-introduces-two-new-ai-powered-features-ready-basket-and-my-shopping-list-5815

Банки и финтех
- Revolut, AIR: https://www.revolut.com/news/revolut_enters_new_era_of_money_intelligence_with_launch_of_ai_assistant/
- The Paypers (AIR в Европе): https://thepaypers.com/fintech/news/revolut-launches-ai-assistant-air-in-ireland-and-europe
- Banken.nl (AIR NL и BE): https://www.banken.nl/nieuws/27371/revolut-brengt-ai-assistent-air-naar-nederlandse-en-belgische-klanten
- Sifted, 09.10.2026 (покупки в AIR, платный доступ, читали пересказ): https://sifted.eu/articles/revolut-agentic-shopping/
- TechTimes, 13.10.2026 (Revolut Pay, мандаты AP2): https://www.techtimes.com/articles/328876/20261013/revolut-converts-payment-network-ai-agent-rail-ahead-protocol-shakeout.htm
- Business Wire через Finviz, 17.11.2026 (Klarna AI-assistant): https://finviz.com/news/424128/from-returns-to-restaurant-bookings-klarnas-ai-assistant-finds-the-best-product-price-buys-it-for-you-and-you-dont-pay-until-it-arrives
- Digital Commerce 360, 20.05.2026 (Klarna в ChatGPT): https://www.digitalcommerce360.com/2026/05/20/klarna-ai-shopping-search-app-openai-chatgpt/
- FF News (bunq Finn): https://ffnews.com/newsarticle/fintech/bunq-makes-its-genai-assistant-finn-fully-conversational
- Monzo blog, 09.2026: https://monzo.com/blog/fca-ai-live-testing-insights
- N26 (AI-инсайты): https://support.n26.com/en-eu/app-and-features/app/ai-powered-insights-module
- TNW, 20.03.2026 (Starling Assistant): https://thenextweb.com/news/starling-assistant-agentic-ai-financial-assistant-uk
- Cleo, 05.02.2026: https://web.meetcleo.com/blog/introducing-autopilot
- PayPal Store Sync: https://developer.paypal.com/store-sync/overview
- Mastercard, 02.06.2026 (Agent Pay в Европе): https://newsroom.mastercard.com/news/europe/en/perspectives/en/2026/europe-is-building-the-foundations-for-trusted-agentic-commerce/
- Visa Agentic Ready, Европа: https://www.mynewsdesk.com/uk/visa/pressreleases/visa-launches-agentic-ready-programme-to-advance-agentic-commerce-in-europe-3437886
- PYMNTS (лимиты Visa для агентов): https://www.pymnts.com/artificial-intelligence-2/2026/visa-launches-agentic-ready-program-to-help-banks-test-ai-payments/
