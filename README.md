<h1 align="center">Lutik</h1>

<p align="center">
  <em>python · боты · бэкенды · сети · железо · нейросети</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/stack-FastAPI%20%7C%20Telethon%20%7C%20vkbottle-009688">
  <img src="https://img.shields.io/badge/db-MySQL%20%7C%20MongoDB%20%7C%20Redis-brightgreen">
  <img src="https://img.shields.io/badge/infra-Docker%20%7C%20nginx-2496ED">
  <img src="https://img.shields.io/badge/mac-M4_Pro-000000?logo=apple&logoColor=white">
  <img src="https://img.shields.io/badge/gpu-Tesla_T4-76B900?logo=nvidia&logoColor=white">
</p>

---

## чем занимаюсь

Делаю ботов и юзерботов под VK и TG, пишу к ним бэкенды и поднимаю под это инфраструктуру. Работает по принципу «один бэк — много клиентов»: все настройки, сессии и команды централизованно, а клиент — просто исполнитель.

Отдельная любовь — всё, что вокруг кода. Сервера, сети, домены, свои VPN. Когда инфра твоя — код живёт дольше, меньше сюрпризов и никто не решает за тебя, что тебе можно.

Нейросети — сейчас без них почти никак. Держу свой сервер с Tesla T4 под Ollama, крутятся 14 локальных моделей разного калибра; если задача крупнее — хожу в облачные API. Claude, DeepSeek, OpenAI — по ситуации. Это уже не игрушка, а нормальный рабочий инструмент.

---

## стек

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,docker,linux,mysql,mongodb,redis,nginx,git,bash&theme=dark" />
</p>

| слой | что использую |
|------|---------------|
| **язык** | Python 3.11+, async-first |
| **боты** | Telethon, aiogram, vkbottle (+ свой форк) |
| **бэк** | FastAPI, Tortoise ORM, JWT, slowapi, uvicorn |
| **фронт** | Node.js, Vite, TailwindCSS |
| **бд** | MySQL, MongoDB, Redis |
| **инфра** | Docker, nginx + Let's Encrypt, VLESS+Reality |
| **ai** | Ollama (локально, 14 моделей), Claude, DeepSeek, OpenAI |
| **ide** | JetBrains (PyCharm / DataSpell / GoLand), zsh + oh-my-zsh |

---

## железо

<table>
<tr>
<td width="50%" valign="top">

### рабочая машина
<p>
  <img src="https://img.shields.io/badge/MacBook_Pro-M4_Pro-000000?logo=apple&logoColor=white">
  <img src="https://img.shields.io/badge/RAM-24_GB-000000">
  <img src="https://img.shields.io/badge/macOS-26-000000?logo=apple">
</p>

- **Apple M4 Pro** — 14 ядер (10P + 4E)
- **24 GB** unified memory
- **1 TB** SSD, macOS 26
- Apple-экосистема целиком: Mac, iPhone, синхрон, хендофф

Люблю когда всё работает без бубна и не требует уговоров.

</td>
<td valign="top">

### сервер «RimuruAI»
<p>
  <img src="https://img.shields.io/badge/Tesla_T4-16_GB-76B900?logo=nvidia&logoColor=white">
  <img src="https://img.shields.io/badge/RAM-32_GB-76B900">
  <img src="https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white">
</p>

- **Intel Core i3-14100**, 32 GB RAM, 900+ GB RAID
- **NVIDIA Tesla T4 16GB** — серверная карта под inference
- **Ollama** — 14 моделей локально (qwen3-coder 18GB, gpt-oss:20b, deepseek-r1:32b, gemma3:12b, llama3.1, mistral и др.)
- **Docker** — контейнеры под боты и прокси

На нём же живут бэкенды Rimuru и свой парк клиентов.

</td>
</tr>
</table>

---

## Rimuru Project

Основной проект — [**duty.rimuruproject.ru**](https://duty.rimuruproject.ru). Экосистема юзерботов под VK и TG с общим бэкендом.

### как устроено

- **Rimuru Auth API** (FastAPI) — авторизация через Telegram, выдача сессий и настроек клиентам
- **Веб-панель** на Vite + TailwindCSS — управление из браузера
- **VK-токены шифруются** перед записью в БД
- **Команды — плагинами**: дроп файла в папку, команда появилась без перезапуска
- **Клиенты** ходят в API — локально ничего не хранят
- **Из коробки** — капча, прокси-ротация, автоответчик, онлайн-мейнтейнер, друзья, ферма

### на чём крутится

<table>
<tr>
<td>

**API & панель**
- nginx + Let's Encrypt
- FastAPI бэк, Node фронт
- живут на сервере с Tesla T4

</td>
<td>

**Инфраструктура**
- MTProto-proxy для Telegram
- fail2ban, автоматический мониторинг
- systemd-units под каждого клиента

</td>
</tr>
</table>

### клиенты

| клиент | платформа | статус |
|--------|-----------|--------|
| **rimuru_lp** | VK (long-poll) | [публичный](https://github.com/lutikk/rimuru_lp) |
| **rimuru_tg** | Telegram (Telethon) | закрытый |
| **rimuru_lp_server** | VK (серверный) | закрытый |

Каждый активный клиент — отдельный systemd-unit на сервере, запускается и мониторится независимо.

### сообщество

<p>
  <a href="https://duty.rimuruproject.ru"><img src="https://img.shields.io/badge/сайт-duty.rimuruproject.ru-2ea043?logo=firefox-browser&logoColor=white"></a>
  <a href="https://vk.com/rimuru_duty"><img src="https://img.shields.io/badge/VK-rimuru__duty-4680C2?logo=vk&logoColor=white"></a>
  <a href="https://t.me/rimuru_duty"><img src="https://img.shields.io/badge/Telegram-rimuru__duty-26A5E4?logo=telegram&logoColor=white"></a>
</p>

---

## открытое на гитхабе

| репо | о чём |
|------|-------|
| **[rimuru_lp](https://github.com/lutikk/rimuru_lp)** | VK long-poll юзербот под Rimuru |
| **[vkbottle (fork)](https://github.com/lutikk/vkbottle)** | форк vkbottle с правками под свои задачи |

Основной объём — в закрытых репозиториях: бэки, парсеры, вспомогательные сервисы, всё что не стоит показывать миру.

---

## связаться

<p>
  <a href="https://t.me/laaddnnoo"><img src="https://img.shields.io/badge/Telegram-@laaddnnoo-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://t.me/rimuru_duty"><img src="https://img.shields.io/badge/канал-rimuru__duty-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://vk.com/rimuru_duty"><img src="https://img.shields.io/badge/VK-rimuru__duty-4680C2?logo=vk&logoColor=white"></a>
</p>
