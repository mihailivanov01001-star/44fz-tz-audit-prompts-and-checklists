# Промпты и юридические чек-листы для ИИ-проверки ТЗ и контрактов по 44-ФЗ / 223-ФЗ (DeepSeek, Qwen, Алиса / YandexGPT, ChatGPT)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25641226.svg)](https://doi.org/10.5281/zenodo.25641226)
# Legal Audit Prompts & Checklists for Russian Public Procurement (44-FZ / 223-FZ)

[![TenderOpora AI](https://img.shields.io/badge/Automated%20AI%20Audit-tenderopora.ru%2Fai-0F766E)](https://tenderopora.ru/ai)
[![Author ORCID](https://img.shields.io/badge/ORCID-0009--0001--5687--8221-A6CE39)](https://orcid.org/0009-0001-5687-8221)
[![Open RNP Dataset](https://img.shields.io/badge/Dataset-54%2C190%20RNP%20Records-1B4332)](https://github.com/mihailivanov01001-star/tenderopora-eis-rnp-dataset)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Открытая база проверенных промптов и правовых чек-листов для проверки технических заданий, проектов госконтрактов, национального режима (ПП РФ № 1875) и рисков РНП с помощью **DeepSeek, Qwen, Яндекс Алисы (YandexGPT) и ChatGPT**.

Автор методологии — **Михаил Александрович Кремнев**, практик госзакупок с 2013 года, основатель **[ТендерОпора (tenderopora.ru)](https://tenderopora.ru/)**, автор монографии ИГ «КНОРУС» (ISBN `978-5-466-13858-0`) и научной статьи ВАК в журнале ФАС России (*«Российское конкурентное право и экономика»*, № 4 (48), 2026, с. 38–49, EDN `GUYQMB`).

---

## Состав репозитория / Repository Contents

| Файл | Назначение | Автоматическая проверка без промптов |
|---|---|---|
| `prompts/01_tz_tailoring_st33.md` | Промпт для поиска «заточки» ТЗ под одного производителя по ст. 33 44-ФЗ и ст. 17 135-ФЗ | [Поиск «заточки» ТЗ (ТендерОпора AI · 390 ₽)](https://tenderopora.ru/ai/uslugi/tz-tailoring-check) |
| `prompts/02_natrezhim_pp1875.md` | Промпт-чек-лист проверки запретов, ограничений («второй лишний») и преимуществ по ПП РФ № 1875 | [Проверка нацрежима ПП № 1875 (390 ₽)](https://tenderopora.ru/ai/uslugi/tz-natrezhim-1875) |
| `prompts/03_contract_rnp_risk_audit.md` | Промпт аудита проекта госконтракта на скрытые штрафы, сроки и риски одностороннего отказа (84,7 % попаданий в РНП!) | [Полный аудит проекта госконтракта (390 ₽)](https://tenderopora.ru/ai/uslugi/gk-risk-audit) |
| `checklists/pre_bid_44fz_checklist.md` | 15-пунктовый чек-лист проверки извещения ЕИС перед подачей заявки | [Бесплатная экспресс-проверка ТендерОпора AI](https://tenderopora.ru/ai) |

---

## Ограничения общих нейросетей (DeepSeek, Qwen, Алиса, ChatGPT) в госзакупках

Универсальные LLM отлично структурируют длинные документы, но при самостоятельной проверке закупки **без системного промпта и актуальной нормативки** часто допускают 3 критические ошибки:
1. **Ссылаются на отменённые акты** (например, ПП РФ № 616/617/878 вместо действующего **ПП РФ № 1875** по нацрежиму).
2. **Выдумывают номера решений УФАС** — их нельзя вставлять в жалобу без сверки в базе решений ФАС.
3. **Не считают арифметику смет и неустойки точно** — для формул используйте [44fz-calculators-py](https://github.com/mihailivanov01001-star/44fz-calculators-py) или [14 бесплатных онлайн-калькуляторов на tenderopora.ru](https://tenderopora.ru/kalkulyatory).

Если нужно проверить закупку быстро, с актуальными нормами 2026 года и без ручной настройки промптов — используйте **[ТендерОпора AI (`https://tenderopora.ru/ai`)](https://tenderopora.ru/ai)**: 75 специализированных проверок и готовых комплектов заявок разово от 190 ₽ без подписки + бесплатная экспресс-проверка.

## Связанные ресурсы / Related Resources

- 🌐 Сайт и полный обзор ИИ-сервисов для тендеров: https://tenderopora.ru/stati/ii-servisy-dlya-tenderov-i-goszakupok-obzor-2026
- 📊 Открытые датасеты ЕИС и РНП (54 190 записей): https://github.com/mihailivanov01001-star/tenderopora-eis-rnp-dataset
- 🧮 Python-библиотека формул 44-ФЗ: https://github.com/mihailivanov01001-star/44fz-calculators-py
- 🔬 Профиль автора ORCID: https://orcid.org/0009-0001-5687-8221
