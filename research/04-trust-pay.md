# 04. Доверие и деньги: агент, который покупает за человека

Дата: 09.12.2026. Только открытые источники, людей не опрашивали. У каждой цифры: источник, год, страна, выборка. Метки: **США**, **оценка** (наш расчёт или вторичный источник), **нет данных**.

## Коротко

1. Советовать и сравнивать агенту доверяют 50-66% европейцев, оплатить самому только 8-14%: оплату отдали бы 8% (Deloitte, 15 стран Европы, n=13 500, 2026), заказ 11% (YouGov, UK, 2026).
2. Наши старые цифры подтвердились: дорогую покупку агенту доверяют 8% (Signicat, 9 стран Европы, n=4 050, 2026). Бронь поездки скорее 7-10%, а не 12% (Accenture, 12 рынков, n=5 003; Expedia, 2026).
3. По продуктам данные расходятся: 41% готовы отдать агенту продукты (Checkout.com, 6 рынков) и только 16% (Sopra Steria, 8 стран Европы, n=8 400). Автоповтор заказа отдали бы 10% (Deloitte), а 47% против того, чтобы ИИ сам вёл регулярные покупки (McKinsey, FR/DE/UK). Реалистичный шаг: агент собирает корзину, человек подтверждает.
4. Банку как оператору агента доверяют больше, чем бигтеху: 27% против 10% в Европе (Sopra Steria) и 20% против 4% в UK (ACI/YouGov). Но 41-59% не доверяют вообще никому.
5. Доверие держится на трёх вещах: финальное подтверждение, лимит трат (в среднем £177 за покупку) и мгновенный отзыв доступа. Ошибки не прощают: 60% в UK бросят агента после первой же.
6. За ассистента для покупок готовы платить 19% (Capgemini, 12 стран), в Германии 5%. Агентские покупки зарабатывают на комиссии магазина (OpenAI 4%) и рекламе (Amazon Rufus), а не на подписке. Финтехи вроде Cleo получают деньги с решения острой денежной боли: аванс до зарплаты дал 62% выручки.
7. Продукты сами по себе возвращают людей (у Picnic через год каждую неделю заказывают 30 из 100 новых клиентов). При этом удержания именно агентских покупок не публикует никто. Единственный публичный пример плохой: через Alexa покупали 2% владельцев, и 90% из них не повторили (2018, США).

---

## 1. Доверяют ли люди агенту покупать за них

### 1.1 Лестница делегирования: где обрывается доверие

| Ступень | Европа | UK | США | Источник |
|---|---|---|---|---|
| Посоветовать, сравнить цены | Найти лучшую цену 34%, сравнить товары 27%, сводка отзывов 29% (все респонденты) | Сравнение цен 66% доверяют | Исследование и сравнение 50-55% | Deloitte 2026, 15 стран Европы, n=13 500; YouGov UK 2026; Bain 2026 |
| Предложить варианты, решает человек | 56% согласны на такой режим | - | - | McKinsey, FR/DE/UK, дек. 2025, n=749 |
| Выбрать финальный товар в рамках бюджета | - | - | 32% (глобально) | Accenture 2026, 16 стран, n>25 000 |
| Собрать корзину | Доверие падает на шаге «предзаполнить корзину» (в процентах не дано) | - | - | McKinsey Европа 2026 |
| Повторить заказ (reorder) | 10% всех респондентов | - | - | Deloitte Европа 2026 |
| Оплатить с подтверждением | - | 37% хотят подтверждать каждую оплату | Купили через агента 12% пользователей Salesforce-опроса | YouGov для GoCardless, UK, n=2 184, 2026; Salesforce 2026 |
| Оплатить самому (чекаут) | 8% всех респондентов | 11% доверяют ИИ размещать заказы; через агента купили 5% | 23% доверяют ИИ проводить платежи; 24% «комфортно», 76% нет | Deloitte 2026; YouGov UK 2026; Salesforce, UK/US/CA/AU, n>2 500, май 2026; Visa/Harris, США, n=2 065, май 2026 |
| Платить без подтверждения | 69% не готовы к покупкам ИИ вообще | 70% отпугнут покупки «без спроса» | 9% глобально дали бы агенту платить | Signicat 2026; ACI/YouGov UK 2026; Accenture 2026 |
| Никому не доверю | 41% не доверяют ни одному провайдеру | 59% не доверяют никому | 24% никогда не отдадут покупки ИИ (6 рынков) | Sopra Steria 2026; ACI/YouGov UK 2026; Checkout.com 2026 |

Вывод: обрыв между «помоги выбрать» (30-66%) и «заплати» (8-12%). В Европе и UK обрыв глубже, чем в США.

### 1.2 Продукты, дорогие вещи, поездки

| Категория | Цифра | Страна, год, выборка | Источник |
|---|---|---|---|
| Маленькая покупка | 19% позволили бы ИИ купить | 9 стран Европы, авг. 2026, n=4 050 (только те, кто оформлял финпродукт за год) | [Signicat через FintechNews](https://fintechnews.ch/aifintech/ai-shopping-agents-consumer-trust-signicat/87360/) |
| Дорогая покупка | 8% | то же | то же |
| Продукты и товары для дома | 16% отдали бы агенту продукты и здоровье (электроника 45%, энергосчета 39%) | 8 стран Европы (FR, BE, DE, UK, IT, ES, NL, NO), фев. 2026, n=8 400 | [Sopra Steria, пресс-релиз, май 2026](https://www.soprasteria.com/docs/librariesprovider2/sopra-steria-corporate/press-releases/pr-sopra-steria_agentic-commerce.pdf?sfvrsn=76a301db_9) |
| Продукты | 41% готовы делегировать продукты, бытовые товары 31% (самые «делегируемые» категории) | 6 рынков, включая UK и US, 2026, выборка в релизе не указана | [Checkout.com, июнь 2026](https://www.checkout.com/newsroom/consumer-demand-for-ai-shopping-is-forming-fast-but-trust-for-agentic-commerce-is-still-catching-up) |
| «Скучные» покупки (продукты, счета, бытовое) | 40% британцев готовы отдать агенту, порог около £200 | UK и US, сент. 2025, n=4 000 (OnePoll) | [Checkout.com, окт. 2025](https://www.checkout.com/newsroom/research-from-checkout-com-reveals-40-of-brits-would-let-ai-agents-handle-routine-shopping-tasks) |
| Продукты, уже купленные через ИИ | 16,8% пользователей ИИ в США купили продукты прямо в ИИ-инструменте за 3 месяца, рост +11,1 п.п. с дек. 2025 (самый быстрый). Больше половины таких покупок повторные | **США**, июнь 2026, опрос 11 088 пользователей ИИ на 11 рынках | [McKinsey, нояб. 2026](https://www.mckinsey.com/featured-insights/charts/from-prompt-to-purchase) |
| Продукты: использование ИИ | 27% пользователей ИИ применяли его для продуктов (электроника 53%) | 15 стран Европы, май 2026, n=7 512 пользователей ИИ | [Deloitte, State of Agentic Commerce in Europe](https://services.google.com/fh/files/emails/deloitte-the-state-of-agentic-commerce-in-europe.pdf) |
| Регулярные покупки автоматически | 47% против того, чтобы ИИ сам вёл регулярные покупки | FR/DE/UK, дек. 2025, n=749 | [McKinsey, апр. 2026](https://www.mckinsey.com/featured-insights/charts/ai-to-browse-but-not-to-buy) |
| Поездки: оплата | 10% полностью отдали бы агенту оплату, сравнение вариантов 40% | 12 рынков, 2026, n=5 003 | [Accenture, сент. 2026](https://www.accenture.com/us-en/insights/travel/win-AI-agent) |
| Поездки: бронь | 8% комфортно бронировать через ИИ-платформу, 66% не доверили бы ассистенту купить или забронировать | 2026, n>5 700, страны не указаны | [Expedia через Skift, апр. 2026](https://skift.com/2026/04/14/expedia-ai-survey-travel-discovery-booking-8-percent/) |
| Сумма без доп. подтверждения | В среднем £177 за покупку | 6 рынков, 2026 | Checkout.com, июнь 2026 |
| Сумма по странам | 21% вообще не дали бы агенту тратить, 44% только до €100, 6% больше €500. В Испании 40% дали бы больше £100, в UK 31% не дали бы ничего | UK, FR, DE, ES, IT, апр. 2025, n≈1 750 | [Ecommpay](https://ecommpay.com/blog/agentic-commerce-and-consumer-trust-what-our-data-reveals/) |

Почему продукты расходятся. В Sopra Steria продукты стоят в одной категории со здоровьем, а опрос репрезентативный. Checkout.com спрашивал про «рутину» и покупателей онлайн. Значит, продукты отдают агенту как рутину, но не как выбор (свежесть, замены, вкус). Подтверждение у McKinsey: «повтор заказа» и «вести регулярные покупки» стоят в самом низу доверия.

### 1.3 Страны Европы

| Страна | Что известно | Источник |
|---|---|---|
| Испания | Лидер: 67% пользовались ИИ в покупках, 62% доверили бы агенту данные карты (UK 33%) | Deloitte 2026; Ecommpay 2025 |
| UK, Франция, Германия | В хвосте по использованию (48-52%), Франция и UK самые осторожные | Deloitte 2026; Sopra Steria 2026 |
| Германия | Готовы платить за ИИ-ассистента для покупок только 5% (по миру 19%) | [Capgemini DE, янв. 2026](https://www.capgemini.com/de-de/news/pressemitteilung/studie-verbrauchertrends-einkaufsverhalten-2026/) |
| Германия, Норвегия | Открытее остальных к делегированию по категориям | Sopra Steria 2026 |

---

## 2. Что повышает доверие

### 2.1 Механики контроля

| Механика | Цифра | Страна, год, выборка | Источник |
|---|---|---|---|
| Финальное подтверждение у человека | 39% называют главным условием | 9 стран Европы, 2026, n=4 050 | Signicat 2026 |
| Возможность остановить ИИ в любой момент | 32% | то же | то же |
| Лимит трат | 30% (топ-1), мгновенный отзыв доступа 29%, лёгкая отмена 28% | 6 рынков, 2026 | Checkout.com, июнь 2026 |
| Чёткие правила, когда агент действует | 76% хотят ограничений; 2/3 доверяют больше, если ИИ объясняет причину | 12 стран, окт.-нояб. 2025, n=12 000 | [Capgemini 2026](https://www.capgemini.com/gb-en/insights/research-library/what-matters-to-todays-consumer-2026/) |
| Подтверждать каждую оплату | 37% | UK, нояб. 2026, n=2 184 | YouGov для GoCardless (через [поиск](https://www.yorkshireeveningpost.co.uk/must-read/half-uk-consumers-let-ai-buy-without-approval-8916805), вторичный) |
| Отдельная карта для агента | 36% пользователей агентов; полный доступ к финансам дали 9% | US/UK/CA/AU, 2026, n>2 500 | [Salesforce](https://salesforce.com/news/stories/ai-first-holiday) |
| Гарантия безопасности, лёгкий возврат | 31% и 30% | UK и US, 2025, n=4 000 | Checkout.com, окт. 2025 |
| Возвратность и явное согласие | Комфорт выше, когда действие обратимо, явно разрешено и его легко проверить | FR/DE/UK, 2025 | [McKinsey Европа, март 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/europes-agentic-commerce-moment-decision-influence-is-here-execution-is-coming) |
| Ошибки | 60% бросят агента после одной ошибки; 44% не доверятся ни при какой экономии; 25% нужна экономия больше 15% | UK, июнь 2026, n=2 080 | [ACI/YouGov через PPC Land](https://ppc.land/60-of-uk-adults-would-drop-an-ai-shopping-agent-after-one-mistake-aci-finds/) |
| Реальные ошибки | 27% пользователей агентов: агент купил слишком дорогое | US/UK/CA/AU, 2026 | [Salesforce через PPC Land](https://ppc.land/76-of-shoppers-dont-want-ai-agents-buying-for-them-salesforce-finds/) |
| Привязка к банковскому счёту | 61% это снизит готовность пользоваться агентом | UK, 2026, n=2 080 | ACI/YouGov |

Противоречие для нас: 61% в UK отпугивает «агент с доступом к счёту», но тот же опрос показывает, что банку доверяют больше всех. Вывод: доверяют банку, который контролирует агента, а не агенту, который получил доступ к счёту.

### 2.2 Банк против бигтеха

| Кому доверят агента для покупок | Банк | Бигтех / ИИ-компания | Ритейлер | Никому | Источник |
|---|---|---|---|---|---|
| Европа (8 стран, n=8 400, фев. 2026) | 27% | Американские техгиганты 10%, европейские стартапы 14% | Крупные европейские ритейлеры 6% | 41% | Sopra Steria 2026 |
| UK (n=2 080, июнь 2026) | 20% (банки и регулируемые платёжные компании) | 4% | 4% | 59% | ACI/YouGov 2026 |
| США (n=2 000, фев. 2026) | 36% доверяют агенту с банком за спиной | 28% независимому агенту; 35% агенту с платёжной сетью | - | - | [Visa/Morning Consult через Chain Store Age](https://chainstoreage.com/visa-consumers-businesses-grow-acceptance-ai-agents) |
| США (n=2 065, май 2026) | Доверие ИИ-платежам растёт с 23% до 61%, если транзакцию защищает Visa | - | - | - | [Visa Trust Index](https://corporate.visa.com/en/sites/visa-perspectives/innovation/visa-trust-index-trust-powers-agentic-commerce.html) |
| США (Bain, апр. 2026) | - | Сторонний ассистент 10% | Собственный ассистент ритейлера 19% | - | [Bain](https://www.bain.com/insights/reality-check-agentic-commerce-in-retail-interactive/) |
| Кто должен возвращать деньги при ошибке (UK) | 3% банки | 54% ИИ-компания | 9% ритейлер | - | ACI/YouGov 2026 |

Прямого сравнения «мой банк против ChatGPT/Amazon» с названиями брендов в открытых данных **нет**. Есть сравнение по типам провайдеров (выше): банк выигрывает везде, где спрашивали.

Справочно: в YouGov UK (2026) доверие к ИИ в финансовых услугах ниже всех секторов (15%, в рознице 21%). Значит, «банк + ИИ» не даёт доверия само по себе. Доверие банку относится к деньгам и платежам, а не к советам ИИ ([YouGov](https://yougov.com/en-gb/articles/53807-consumer-trust-in-ai-for-retail-remains-low-in-britain-especially-among-older-adults)).

---

## 3. Готовность платить

### 3.1 Готовность платить за ассистента или консьержа (опросы)

| Что | Цифра | Страна, год, выборка | Источник |
|---|---|---|---|
| Платить подпиской или разово за чат-бота или виртуального шопинг-ассистента | 19% | 12 стран, окт.-нояб. 2025, n=12 000 | [Capgemini, пресс-релиз, янв. 2026](https://www.capgemini.com/gb-en/news/press-releases/consumers-are-balancing-spending-on-essentials-with-small-indulgences-that-provide-an-emotional-boost/) |
| То же, Германия | 5% | Германия, тот же опрос | Capgemini DE 2026 |
| Не доверят агенту ни при какой экономии | 44% | UK, 2026, n=2 080 | ACI/YouGov 2026 |

### 3.2 Сколько реально платят за похожие продукты

| Продукт | Цена | Доля платящих / масштаб | Источник |
|---|---|---|---|
| ChatGPT (Go, Plus, Pro) | $8 / $20 / $200 в месяц (цены OpenAI) | Фев. 2026: 50 млн платящих при 900 млн WAU, это больше 5% | [TechCrunch, фев. 2026](https://techcrunch.com/2026/02/27/chatgpt-reaches-900m-weekly-active-users) |
| ChatGPT, конец 2026 | - | Больше 100 млн платящих при 1,2 млрд WAU, около 8% (**оценка**, вторичный источник) | [FourWeekMBA](https://fourweekmba.com/ai-chatgpt-tops-100m-paying-subscribers-double-februarys-50m/) |
| Cleo (**США**) | Plus $5,99, Pro $8,99, Builder $14,99 в месяц | Конец 2025: 1,3 млн платящих. Выручка 2025 $254 млн: 61,7% комиссии за аванс до зарплаты, 35,3% подписки, 3% комиссии и интерчейндж | [Sacra по отчётности](https://sacra.com/c/cleo) |
| Revolut | Premium €9,99, Metal €15,99, Ultra €55 в месяц | Подписки 2025: $936 млн (+67%), число платящих +42% за год; 68,3 млн клиентов. Сколько платит в штуках: **нет данных** | [Revolut, отчёт 2025](https://www.revolut.com/annual-report-2025/) |
| Monzo (UK) | Perks, Extra, Max | FY2025: доход от подписок £75,2 млн (+50%), около 0,9-1 млн платящих из 12 млн клиентов, около 8% (**оценка**). FY2026: больше 1,6 млн платящих (+49%) | [FinTech Global](https://fintech.global/2025/06/02/monzos-profit-soars-8x-to-113-9m-as-customer-base-hits-12m/), [Monzo](https://monzo.com/annual-report/2026) |
| Plum (UK, ЕС) | Несколько тарифов | ARR £34 млн (+60%), операционная прибыль с янв. 2026. Выручка: подписки, комиссия с активов, транзакции | [FF News, апр. 2026](https://ffnews.com/newsarticle/fintech/smart-money-app-plum-reaches-profitability/) |
| Instacart+ (**США**) | $99 в год или $9,99 в месяц | Члены дают большую часть GTV и заказов (точный % не раскрыт) | [Instacart](https://instacart.com/plus); [транскрипт Q4 2025](https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript) |
| Amazon Prime (**США**) | $14,99 в месяц / $139 в год (цены Amazon) | Около 200 млн человек (CIRP, 2025); около 75% домохозяйств (eMarketer) | [CIRP](https://cirpamazon.substack.com/p/us-amazon-prime-membership-keeps) |
| Picnic Family (NL, DE) | €2,99-3,99 в месяц | Скидка 10% на овощи и фрукты, бронь слота; гарантия: вернут разницу, если подписка не окупилась | [RetailDetail, сент. 2025](https://www.retaildetail.eu/news/food/online-supermarket-picnic-launches-subscription-model/) |

Закономерность: за продуктовые подписки (Prime, Instacart+, Picnic) платят за **доставку и скидку**, а не за выбор. Picnic даже гарантирует, что подписка окупится. Прямой платной подписки на «автоматическую корзину» в открытых данных **нет**.

### 3.3 На чём зарабатывают агентские покупки

| Модель | Пример | Цифра | Источник |
|---|---|---|---|
| Комиссия с магазина | ChatGPT Instant Checkout | 4% с продажи для мерчантов Shopify (с янв. 2026). В марте 2026 OpenAI свернул встроенный чекаут в пользу оплаты на стороне магазина | [PYMNTS](https://www.pymnts.com/news/ecommerce/2026/shopify-merchants-to-pay-4percent-fee-on-sales-made-through-chatgpt-checkout); [Checkout.com](https://checkout.com/blog/openai-agentic-commerce-shift) |
| Реклама и рост продаж платформы | Amazon Rufus | Около $12 млрд дополнительных продаж в год (2025), больше 300 млн пользователей | [PPC Land](https://ppc.land/amazons-ai-shopping-assistant-drove-12-billion-in-sales-for-2025/) |
| Комиссия и реклама ритейлера | Instacart в ChatGPT | Полный чекаут в чате с дек. 2025; данных о выручке канала **нет** | [OpenAI](https://openai.com/index/instacart-partnership) |
| Кредит и комиссия за скорость | Cleo | 62% выручки 2025: плата за срочный аванс | Sacra |
| Подписка | Revolut, Monzo, Cleo | См. 3.2 | - |

Сигнал против встроенной оплаты: у Walmart покупки внутри ChatGPT конвертировались примерно в 3 раза хуже, чем переходы на сайт Walmart. Walmart вышел из пилота Instant Checkout (март 2026, **США**) ([Search Engine Land](https://searchengineland.com/walmart-chatgpt-checkout-converted-worse-472071)).

---

## 4. Удержание: пользуются ли агентом для покупок регулярно

### 4.1 Агентские и голосовые покупки

| Что | Цифра | Страна, год | Источник |
|---|---|---|---|
| Alexa, покупки голосом | Покупали 2% владельцев устройств, около 90% из них не повторили | **США**, 2018, внутренние данные Amazon по данным The Information (вторичный источник) | [TechCrunch, 2018](https://techcrunch.com/2018/08/06/surprise-no-one-buys-things-via-alexa) |
| Покупки прямо в ИИ-инструменте | Продукты 16,8% пользователей ИИ за 3 месяца, повторные покупки больше половины во всех категориях | **США**, июнь 2026, 11 088 пользователей ИИ | McKinsey, нояб. 2026 |
| Регулярное использование ИИ для покупок | 35-40% ИИ-покупателей используют регулярно (продукты, красота, одежда вместе) | **США**, апр. 2026 | Bain, нояб. 2026 |
| Частота у пользователей агентов | 28% дают агенту задачи несколько раз в день (в основном сравнение и отзывы, не покупка) | US/UK/CA/AU, 2026 | Salesforce через PPC Land |
| Привыкание | Пользуются ИИ для покупок чаще, чем полгода назад: 57-60% по возрастам | 15 стран Европы, май 2026, n=7 512 | Deloitte Европа 2026 |
| Чекаут в ChatGPT | У Walmart конверсия в 3 раза ниже, чем при переходе на сайт; пилот закрыт | **США**, март 2026 | Search Engine Land / WIRED |
| Rufus | MAU +115% за год, вовлечённость +400% (Q1 2026) | **США** и др., 2026 | [Modern Retail](https://www.modernretail.co/technology/amazon-says-its-ai-shopping-assistant-is-gaining-traction-with-rufus-users-up-115/) |
| Retention агента для продуктов (Instacart в ChatGPT, Ocado, Picnic, Amazon Auto Buy) | **нет данных** | - | - |

### 4.2 Повторяемость продуктовых заказов (база для «автоматической корзины»)

| Что | Цифра | Страна, год | Источник |
|---|---|---|---|
| Совпадение онлайн-корзин | Онлайн-корзины от недели к неделе совпадают больше чем в 2 раза сильнее, чем в магазине; разнообразие на 10% ниже | **США**, Instacart, 2023, 4 388 домохозяйств | [Cornell](https://news.cornell.edu/node/327469) |
| Старт с прошлых покупок | 82% онлайн-покупателей начинают с ранее купленного | **США**, 210 Analytics/IRI (год не указан, вторичный) | [Supermarket News](https://supermarketnews.com/grocery-technology/5-things-online-grocery-shoppers-gravitate-toward) |
| Ocado Retail | Около 470-491 тыс. заказов в неделю при 1,2 млн активных клиентов (за 12 недель). Отсюда примерно 1 заказ в 2,5 недели (**оценка**). Корзина около 44 позиций, £122 (FY24) | UK, 2025 | [Retail Gazette](https://www.retailgazette.co.uk/blog/2025/09/ocado-retail-posts-strong-revenue-growth-due-to-higher-orders/); [Ocado Group](https://www.ocadogroup.com/investors/results-and-presentations/half-year-results-2025) |
| Picnic | Из 100 новых клиентов 30 через год заказывают почти каждую неделю (дата не указана); 3,6 млн клиентов в NL/DE/FR (2025) | NL, DE, FR | [RetailDetail](https://www.retaildetail.eu/news/food/how-picnic-made-free-delivery-profitable/); [NL Times, июль 2026](https://nltimes.nl/2026/07/20/online-supermarket-picnic-growing-fast-still-suffering-losses-due-investments) |
| Instacart | Удержание новых клиентов лучшее с начала 2023; средний чек около $110; члены Instacart+ удерживаются лучше | **США**, Q4 2025 | [Instacart IR](https://investors.instacart.com/static-files/1ec60b9a-875a-4752-b366-2457df02bb7d) |
| Еженедельные ассистенты | 52% пользуются ассистентами для автоповтора заказа или плана питания хотя бы раз в неделю (формулировка Capgemini) | 12 стран, 2025, n=12 000 | Capgemini 2026 |

Вывод по удержанию: сама задача частая (раз в 1-2 недели) и повторяемая. Корзину легко предсказать. Но удерживает людей магазин (доставка, слоты, скидки), а не агент. Данных, что люди регулярно возвращаются именно к агенту, который покупает, в открытом доступе нет. Единственный публичный кейс (Alexa) отрицательный, и он старый.

---

## 5. Если 20 интервью покажут «справляюсь сам и не плачу»

### 5.1 Какие данные помогают выбрать следующую задачу

| Сигнал | Как мерить в интервью | Открытый ориентир | Источник |
|---|---|---|---|
| Частота | Сколько раз за последний месяц задача возникала (факт, не мнение) | Продукты: 1 заказ в 1-2 недели (Ocado, Picnic) | См. раздел 4 |
| Боль в деньгах | Последний случай: сколько потерял (пени, овердрафт, просрочка, переплата) | Cleo: люди платят за срочный аванс до зарплаты (62% выручки) | Sacra |
| Уже платит за обходной путь | Кому сейчас платит: бухгалтер, приложение, комиссия за срочность | Revolut и Monzo: подписки растут на 42-67% в год | Отчёты Revolut, Monzo |
| Готов делегировать | На какой ступени лестницы (1.1) человек готов отдать задачу | Совет 50-66%, оплата 8-12% | Раздел 1 |
| Терпимость к ошибке | Что будет, если агент ошибётся один раз | 60% бросят после одной ошибки (UK) | ACI/YouGov |
| Тест ценности после пилота | Доля «очень расстроюсь, если продукт исчезнет»: ориентир 40% и выше | Метод Шона Эллиса | [First Round Review](https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit/) |
| Приоритет задач | Важность и неудовлетворённость по шкале, score = важность + (важность − удовлетворённость) | Outcome-Driven Innovation | [Strategyn](https://strategyn.com/outcome-driven-innovation-process/) |

Правило выбора (наша рекомендация, не из источников): брать задачу, где одновременно (а) частота не реже раза в месяц, (б) у человека был недавний случай с потерей денег и (в) он уже платит кому-то за обходной путь. «Справляюсь сам» плюс «не плачу» плюс «редко» значит, что задачу надо менять.

### 5.2 Финтехи, которые сменили основную задачу

| Компания | Было | Стало | Что сработало | Источник |
|---|---|---|---|---|
| Cleo (UK → US) | 2016-2017: бесплатный чат-бот в Messenger отвечает про траты и бюджет | С 2018 фокус на США; в фев. 2022 приложение убрали из UK. Деньги приносят подписки с авансом до зарплаты и кредитной историей. В 2026 вернулись в UK | Выручка 2025 $254 млн, 62% из неё плата за аванс. Риск: штраф FTC $17 млн (2025) за обман по сумме и скорости аванса | [Sacra](https://sacra.com/c/cleo); [Cleo FAQ](https://faqs.meetcleo.com/en/articles/5894295-cleo-s-taking-a-break-from-the-uk); [FTC](https://www.ftc.gov/news-events/news/press-releases/2025/03/cash-advance-company-cleo-ai-agrees-pay-17-million-result-ftc-lawsuit-charging-it-deceives-consumers) |
| Plum (UK) | 2017: чат-бот в Messenger, автосбережения мелкими суммами | Приложение сбережений и инвестиций, ISA, платные тарифы | ARR £34 млн, прибыль с 2026; доход от подписок, активов и транзакций | [TechCrunch 2019](https://techcrunch.com/2019/05/02/plum-ios/); FF News 2026 |
| Yolt (ING, UK/NL) | Потребительское приложение для учёта денег (open banking) | Дек. 2021 закрыли и ушли в B2B open banking, к апр. 2023 закрыли и его | Учёт денег для людей не окупился | [ING, 2021](https://ing.com/news/2021/09/yolt-to-focus-on-growth-of-yolt-technology-services-as-it-intends-to-close-its-smart-money-app.html); [ING, 2022](https://www.ing.com/Newsroom/News/Yolt-to-phase-out-its-business-to-business-open-banking-operations.htm) |
| Mint (Intuit, **США**) | Бесплатный бюджетный трекер | Закрыт 23.03.2024, пользователей перевели в Credit Karma (кредитные продукты). Бюджеты туда не перенесли | Бесплатный учёт трат уступил модели «подбор кредитов» | [Bloomberg, 2023](https://www.bloomberg.com/news/articles/2023-11-01/intuit-winds-down-personal-finance-app-mint-shifts-users-to-credit-karma); [NerdWallet](https://www.nerdwallet.com/article/finance/mint-app-closing-what-it-means-how-to-pick-a-new-budget-service) |
| Emma (UK) | Бюджетное приложение с платными тарифами | В 2025 добавили канал B2B: Emma for Employers (финансовое здоровье как льгота) | Смена плательщика, а не задачи | [Emma blog, 2025](https://emma-app.com/blog/what-we-chose-to-build-at-emma-in-2025) |
| Monzo (UK) | Банк, долго без устойчивой монетизации | Платные тарифы Perks, Extra, Max плюс кредиты | Подписки £75,2 млн (FY2025), больше 1,6 млн платящих (FY2026) | FinTech Global 2025; Monzo 2026 |

Общий урок кейсов: «помочь разобраться в тратах» сам по себе плохо монетизируется (Mint, Yolt). Деньги появляются там, где продукт закрывает острую денежную ситуацию (Cleo: не хватает до зарплаты) или даёт доход и статус (Plum: инвестиции; Monzo, Revolut: тарифы с перками).

---

## Что не нашли (нет данных)

- Klarna, BCG: свежих опросов именно о доверии к агенту, который покупает, в открытом доступе не нашли.
- Сравнение доверия «мой банк против ChatGPT/Amazon» с названиями брендов.
- Удержание пользователей агентских продуктовых покупок (Instacart в ChatGPT, Amazon Auto Buy, Ocado, Picnic).
- Число платящих клиентов Revolut в штуках.
- Европейская цифра по брони поездок агентом отдельно от глобальной.

## Источники

1. Deloitte, The Human and the Agent: State of Agentic Commerce in Europe, опрос 01-31.05.2026, 15 стран, n=13 500. https://services.google.com/fh/files/emails/deloitte-the-state-of-agentic-commerce-in-europe.pdf
2. Signicat / Sapio Research, авг. 2026, 9 стран Европы, n=4 050. https://fintechnews.ch/aifintech/ai-shopping-agents-consumer-trust-signicat/87360/
3. Sopra Steria / Cluster17, фев. 2026, 8 стран Европы, n=8 400. https://www.soprasteria.com/docs/librariesprovider2/sopra-steria-corporate/press-releases/pr-sopra-steria_agentic-commerce.pdf?sfvrsn=76a301db_9
4. McKinsey, Europe's agentic commerce moment, март 2026 (опрос дек. 2025, FR/DE/UK, n=749). https://www.mckinsey.com/capabilities/quantumblack/our-insights/europes-agentic-commerce-moment-decision-influence-is-here-execution-is-coming ; график: https://www.mckinsey.com/featured-insights/charts/ai-to-browse-but-not-to-buy
5. McKinsey, From prompt to purchase, нояб. 2026 (июнь 2026, 11 088 пользователей ИИ, 11 рынков, показаны США). https://www.mckinsey.com/featured-insights/charts/from-prompt-to-purchase
6. ACI Worldwide / YouGov, 19-22.06.2026, UK, n=2 080. https://ppc.land/60-of-uk-adults-would-drop-an-ai-shopping-agent-after-one-mistake-aci-finds/
7. YouGov UK, Consumer trust in AI for retail, янв. 2026. https://yougov.com/en-gb/articles/53807-consumer-trust-in-ai-for-retail-remains-low-in-britain-especially-among-older-adults
8. Checkout.com, Agentic Commerce 2026, июнь 2026, 6 рынков. https://www.checkout.com/newsroom/consumer-demand-for-ai-shopping-is-forming-fast-but-trust-for-agentic-commerce-is-still-catching-up
9. Checkout.com / OnePoll, сент. 2025, UK и US, n=4 000. https://www.checkout.com/newsroom/research-from-checkout-com-reveals-40-of-brits-would-let-ai-agents-handle-routine-shopping-tasks
10. Ecommpay, апр. 2025, UK/FR/DE/ES/IT, n≈1 750. https://ecommpay.com/blog/agentic-commerce-and-consumer-trust-what-our-data-reveals/
11. Accenture, Talk to My AI Agent, 2026, 16 стран, n>25 000. https://www.thediplomat.ro/2026/06/09/accenture-study-74-of-consumers-are-ready-to-let-an-ai-agent-shop-on-their-behalf/
12. Accenture, Win the AI agent, win the traveler, сент. 2026, 12 рынков, n=5 003. https://www.accenture.com/us-en/insights/travel/win-AI-agent
13. Expedia Group через Skift, апр. 2026. https://skift.com/2026/04/14/expedia-ai-survey-travel-discovery-booking-8-percent/
14. Capgemini, What matters to today's consumer 2026, окт.-нояб. 2025, 12 стран, n=12 000. https://www.capgemini.com/gb-en/news/press-releases/consumers-are-balancing-spending-on-essentials-with-small-indulgences-that-provide-an-emotional-boost/ ; Германия: https://www.capgemini.com/de-de/news/pressemitteilung/studie-verbrauchertrends-einkaufsverhalten-2026/
15. Salesforce Consumer Shopping Survey 2026, US/UK/CA/AU, n>2 500. https://salesforce.com/news/stories/ai-first-holiday ; UK: https://www.salesforce.com/uk/news/?p=74488 ; разбор: https://ppc.land/76-of-shoppers-dont-want-ai-agents-buying-for-them-salesforce-finds/
16. Visa / Morning Consult, 29.01-06.02.2026, США, n=2 000. https://chainstoreage.com/visa-consumers-businesses-grow-acceptance-ai-agents
17. Visa Trust Index / Harris Poll, 26-28.05.2026, США, n=2 065. https://corporate.visa.com/en/sites/visa-perspectives/innovation/visa-trust-index-trust-powers-agentic-commerce.html
18. Bain, Reality check: agentic commerce in retail, нояб. 2026 (опрос апр. 2026). https://www.bain.com/insights/reality-check-agentic-commerce-in-retail-interactive/
19. dunnhumby через Grocery Gazette, июль 2026, Европа. https://www.grocerygazette.co.uk/2026/07/10/ai-assisted-grocery/
20. OpenAI / TechCrunch, фев. 2026. https://techcrunch.com/2026/02/27/chatgpt-reaches-900m-weekly-active-users
21. Sacra, Cleo. https://sacra.com/c/cleo
22. Revolut Annual Report 2025. https://www.revolut.com/annual-report-2025/
23. Monzo: https://fintech.global/2025/06/02/monzos-profit-soars-8x-to-113-9m-as-customer-base-hits-12m/ ; https://monzo.com/annual-report/2026
24. Plum, FF News, апр. 2026. https://ffnews.com/newsarticle/fintech/smart-money-app-plum-reaches-profitability/
25. Instacart+: https://instacart.com/plus ; Q4 2025: https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript
26. CIRP, Amazon Prime, янв. 2026. https://cirpamazon.substack.com/p/us-amazon-prime-membership-keeps
27. Picnic Family, RetailDetail, сент. 2025. https://www.retaildetail.eu/news/food/online-supermarket-picnic-launches-subscription-model/
28. OpenAI 4% fee, PYMNTS, янв. 2026. https://www.pymnts.com/news/ecommerce/2026/shopify-merchants-to-pay-4percent-fee-on-sales-made-through-chatgpt-checkout ; отказ от Instant Checkout: https://checkout.com/blog/openai-agentic-commerce-shift
29. Walmart в ChatGPT, март 2026. https://searchengineland.com/walmart-chatgpt-checkout-converted-worse-472071
30. Amazon Rufus. https://ppc.land/amazons-ai-shopping-assistant-drove-12-billion-in-sales-for-2025/ ; https://www.modernretail.co/technology/amazon-says-its-ai-shopping-assistant-is-gaining-traction-with-rufus-users-up-115/
31. Alexa voice shopping, 2018. https://techcrunch.com/2018/08/06/surprise-no-one-buys-things-via-alexa
32. Cornell, онлайн-корзины, 2023. https://news.cornell.edu/node/327469
33. Ocado Retail. https://www.retailgazette.co.uk/blog/2025/09/ocado-retail-posts-strong-revenue-growth-due-to-higher-orders/ ; https://www.ocadogroup.com/investors/results-and-presentations/half-year-results-2025
34. Picnic. https://www.retaildetail.eu/news/food/how-picnic-made-free-delivery-profitable/ ; https://nltimes.nl/2026/07/20/online-supermarket-picnic-growing-fast-still-suffering-losses-due-investments
35. Instacart IR, Q4 2025. https://investors.instacart.com/static-files/1ec60b9a-875a-4752-b366-2457df02bb7d
36. Cleo: FTC 2025 https://www.ftc.gov/news-events/news/press-releases/2025/03/cash-advance-company-cleo-ai-agrees-pay-17-million-result-ftc-lawsuit-charging-it-deceives-consumers ; уход из UK https://faqs.meetcleo.com/en/articles/5894295-cleo-s-taking-a-break-from-the-uk
37. Yolt: https://ing.com/news/2021/09/yolt-to-focus-on-growth-of-yolt-technology-services-as-it-intends-to-close-its-smart-money-app.html ; https://www.ing.com/Newsroom/News/Yolt-to-phase-out-its-business-to-business-open-banking-operations.htm
38. Mint: https://www.bloomberg.com/news/articles/2023-11-01/intuit-winds-down-personal-finance-app-mint-shifts-users-to-credit-karma ; https://www.nerdwallet.com/article/finance/mint-app-closing-what-it-means-how-to-pick-a-new-budget-service
39. Emma, 2025. https://emma-app.com/blog/what-we-chose-to-build-at-emma-in-2025
40. Методы: Sean Ellis test https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit/ ; ODI https://strategyn.com/outcome-driven-innovation-process/
