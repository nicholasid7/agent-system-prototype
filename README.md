# Multi-Agent Bank Deposits Search System

[![Python](https://img.shields.io/badge/python-3.10-blue)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-black)](https://langchain.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Pet-project: Мультиагентная система для поиска и анализа вкладов в российских банках с использованием LangChain и LLM (GPT-4o-mini).**

Система автоматически ищет актуальные ставки по вкладам в топ-10 банках России (Сбербанк, ВТБ и др.), анализирует данные, формирует отчёт и отправляет в Telegram. Использует ReAct-агенты, структурированный вывод (Pydantic), память (ConversationSummaryBufferMemory + FAISS) и инструменты поиска (DuckDuckGo).

## 🎯 Цели проекта
- Автоматизировать мониторинг ставок по вкладам (>7%, мин. сумма ≤100k руб.).
- Интегрировать интернет-поиск с fallback-заглушками для надёжности (с возможностью использования APIs для получения данных о депозитах).
- Демонстрировать навыки: LangChain, LLM-агенты, structured output, vector DB etc.
- Прототип для production: масштабируемость через async, сессии etc.

## 🏗️ Архитектура
Система состоит из 4 агентов (ReAct-based) и оркестратора:

- **Searcher**: Ищет ставки через DuckDuckGo (SearchBankRates), fallback на статические данные (GetBankDepositRate). Промпт: "Обработай каждый банк: поиск → парсинг → fallback если >25% или 0%".
- **Analyzer**: Парсит вывод Searcher (regex), фильтрует (>7%, мин. ≤100k), сортирует по rate descending, использует Pydantic для JSON.
- **Reporter**: Формирует отчёт (summary + топ-5) в structured JSON (OutputFixingParser).
- **Notifier**: Отправляет отчёт в Telegram (async Bot).

**Компоненты**:
- **LLM**: GPT-4o-mini (temperature=0 для детерминизма).
- **Память**: Краткосрочная (ConversationSummaryBufferMemory), долгосрочная (FAISS vector store).
- **Инструменты**: DuckDuckGoSearchResults, custom tools (parse_search_results).
- **Вывод**: Structured (Pydantic Deposit/Report), с фиксингом ошибок.

<image-card alt="Архитектура" src="docs/architecture.png" ></image-card>  <!-- Добавьте диаграмму из Draw.io -->

## 📊 Пример вывода
### Топ-5 вкладов (из логов, с учетом акций):
- Сбербанк: 30.0% (мин. 10000 руб., 3 месяца)
- Альфа-Банк: 26.69% (мин. 10000 руб., 3 месяца)
- ВТБ: 19.0% (мин. 10000 руб., 3 месяца)
- Росбанк: 18.5% (мин. 10000 руб., 3 месяца)
- Газпромбанк: 17.0% (мин. 10000 руб., 3 месяца)

## 🔧 Установка и запуск
1. Клонируйте репозиторий:
* git clone https://github.com/yourusername/multi-agent-bank-deposits-search.git
* cd multi-agent-bank-deposits-search

2. Установите зависимости:
pip install -r requirements.txt

3. Настройте .env (скопируйте .env.example):
OPENAI_API_KEY=your_openai_key
TELEGRAM_TOKEN=your_bot_token
CHAT_ID=your_chat_id
SERPER_API_KEY=optional_for_google_search

4. Запуск (Jupyter или скрипт):
a) в Jupyter `await orchestrate_deposits()`.

**Зависимости** (requirements.txt):
- langchain, langchain_openai, langchain_community
- faiss-cpu, pydantic, python-telegram-bot, python-dotenv
- nest_asyncio (для Jupyter)

## 🚀 Roadmap
- Интеграция API банков (SberAPI, Tinkoff OpenAPI etc).
- Monitoring: Prometheus для метрик (latency, error rate).
- UI: Streamlit dashboard для топ-5.
- Масштабирование: ежедневный отчёт.

## 📝 Лицензия
MIT License — свободное использование.

## 🤝 Контакты
- Автор: [nicholas_id](https://github.com/nicholasid7)

---

*Pet-project developed in October 2025 as a demo of LangChain multi-agent systems.*