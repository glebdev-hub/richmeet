---
title: RichMeet
---

<style>
.rm-store { display:inline-block; margin:8px 0 18px; padding:10px 20px; border-radius:10px; background:#1D1D1F; color:#fff !important; font-weight:600; text-decoration:none; }
.rm-store.soon { background:#E5E5EA; color:#3A3A3C !important; cursor:default; }
.rm-shots img { width:100%; border-radius:8px; border:1px solid #E5E5EA; margin:6px 0 14px; }
table.rm-cmp td, table.rm-cmp th { text-align:center; } table.rm-cmp td:first-child, table.rm-cmp th:first-child { text-align:left; }
</style>

# RichMeet: Private Work Memory

**Your work, remembered. Privately.** Every meeting becomes notes, tasks and answers, with live translation for calls in another language. All on your Mac, with no bot in the call.

{% if site.appstore_url != "" %}<a class="rm-store" href="{{ site.appstore_url }}">Download on the Mac App Store</a>{% else %}<span class="rm-store soon">Coming soon to the Mac App Store</span>{% endif %}

*[Русская версия ниже](#по-русски)*

- **Ask anything about your meetings.** Answers quote the exact phrase and link to the meeting or document it came from.
- **Every promise, tracked.** Decisions, tasks, owners and deadlines from all your meetings in one list, overdue ones highlighted, plus daily, weekly and monthly reports.
- **Nothing leaves your Mac. Not even the AI.** Speech recognition, summaries and translation run on your Mac. No account, no cloud, no bot in the call.
- **Understand any call, live.** Live translation with no minute limits, free, in English, Russian and Thai plus the other languages your Mac supports, with Auto mode for two-language calls.
- **Your names and terms, spelled right.** A glossary guides speech recognition itself, not just the text afterwards — and RichMeet already knows your name, the people from past meetings and today's Calendar event.
- **Knows what to say next.** Prompter suggests three short replies in the other person's language, with a translation, so you can answer, not just understand.

<div class="rm-shots">
<img src="screenshots/en/01-ask.jpg" alt="Ask across meetings">
<img src="screenshots/en/02-tasks-reports.jpg" alt="Tasks and weekly report">
<img src="screenshots/en/03-private-summary.jpg" alt="Meeting summary made on your Mac">
</div>

## Glossary for names and terms
Mistakes in names, company names and jargon are the most common complaint about meeting transcripts. Most apps fix them after the fact, if at all. RichMeet passes your words to speech recognition as hints, so they are heard right in the first place. You list them once, in two simple tables:

- **Names and terms** — passed as hints to Apple speech recognition and to Whisper; add a translation (retention → Bindung) and the AI model translates the term your way;
- **Recognition corrections** — "recognized as → correct spelling" (at last → Atlas): fixed automatically in live transcripts;
- **No typing needed:** select a word or phrase in a transcript and choose *Fix*, *Add to glossary* or *Add correction* — and fix the past meeting in the same step;
- **Hints you don't have to write:** your own name, the names of people from earlier meetings and the title and attendees of the Calendar event are added automatically;
- summaries, reports and answers keep your spelling.

Up to 20 glossary entries in the free version (both tables together), unlimited in Pro.

## During the call
- **Live translation** in the app window or as **floating subtitles** over Zoom, Teams, Meet or any video. Subtitles scroll smoothly, like TV captions, without jumps.
- **Prompter:** RichMeet suggests three short replies in the other person's language, with a translation, based on the last lines of the conversation and your project notes. Click to copy, or type your own answer and get it translated.
- **Works with any call app:** Zoom, Microsoft Teams, Google Meet, Slack, Webex, FaceTime, Telegram, WhatsApp, Signal, Discord and many more, plus calls in any browser. RichMeet notices when a call starts and ends.
- **Mute your mic for RichMeet with ⌃⌥M** from any app: your side stops being recorded and translated, the other side keeps going. Visible in the menu bar and on the recording badge.
- **Join and record in one click:** a minute before a Calendar meeting RichMeet offers *Join & record*. It opens the Zoom, Meet, Teams or Telemost link from the event, starts recording, and stops by itself a few seconds after the call ends.
- If you start talking while your mic is muted for RichMeet, it tells you.
- No audio setup: RichMeet picks the right microphone itself and doesn't take over your AirPods.
- **Always at hand:** right-click the Dock icon to record, to stop and get the summary, or to start live translation; ⌘R records from anywhere in the app, and a red dot on the Dock icon shows a recording is on. RichMeet can open at login.

## Private by design
Speech recognition (Apple, on device), translation (Apple Translate or the built-in model) and summaries run on your Mac. No account, no analytics, no recordings sent anywhere. RichMeet listens to your Mac's audio, so it works the same with any call app or video, and nobody is added to the call. Calendar events are read on your Mac only, and only if you allow it. Cloud models (Claude, OpenAI, DeepSeek, Kimi) are optional and used only with your own API key.

## An organizer on top of your meetings
- Summary with decisions, tasks, owners and deadlines.
- Tasks across all meetings, overdue ones highlighted; daily, weekly and monthly reports.
- Ask questions about all your meetings and your own documents — each answer quotes the exact line and lets you replay that moment of the recording.
- **Mac Calendar built in:** upcoming calls appear next to your recorded meetings (day, week, month), with *Join* and *Record*; a recording takes the event's name, and RichMeet reminds you a minute before a call.
- Projects, search, notes, export to PDF, Word and Markdown.
- Access for AI assistants (MCP): Claude and other assistants can read your meetings locally, read-only.

<div class="rm-shots">
<img src="screenshots/en/04-subtitles-over-call.jpg" alt="Floating subtitles over a call">
<img src="screenshots/en/05-prompter.jpg" alt="Prompter">
<img src="screenshots/en/06-calendar.jpg" alt="Calendar">
<img src="screenshots/en/07-glossary.jpg" alt="Glossary of names and terms">
</div>

## How it compares
By category of product, as they usually work (individual products differ).

<table class="rm-cmp">
<tr><th></th><th>RichMeet</th><th>Cloud meeting note-takers</th><th>Live subtitle translators</th><th>Local transcription apps</th></tr>
<tr><td>Live translation during the call</td><td>✓</td><td>rarely</td><td>✓</td><td>—</td></tr>
<tr><td>Reply suggestions in the other person's language</td><td>✓</td><td>—</td><td>rarely</td><td>—</td></tr>
<tr><td>Summary, tasks and deadlines</td><td>✓</td><td>✓</td><td>—</td><td>sometimes</td></tr>
<tr><td>Organizer: tasks across meetings, reports</td><td>✓</td><td>partly, on higher plans</td><td>—</td><td>—</td></tr>
<tr><td>Processing on your Mac</td><td>✓</td><td>—</td><td>varies</td><td>✓</td></tr>
<tr><td>No bot joins the call</td><td>✓</td><td>often a bot</td><td>✓</td><td>✓</td></tr>
<tr><td>Free tier without minute limits</td><td>✓ live translation</td><td>monthly minutes</td><td>usually minutes</td><td>varies</td></tr>
<tr><td>Glossary that guides speech recognition</td><td>✓ plus names from Calendar and past meetings</td><td>some</td><td>some</td><td>some</td></tr>
</table>

## Free and Pro

| | Free | Pro |
|---|:---:|:---:|
| Live translation in the app window — all languages, no limits | ✓ | ✓ |
| Meeting recording, transcription and the whole archive | ✓ | ✓ |
| Calendar (with Mac Calendar events) and search | ✓ | ✓ |
| Full summary: decisions, tasks, owners, deadlines | first 10 meetings, then a brief summary | every meeting |
| Ask across all your meetings | 10 questions to try | unlimited |
| Glossary of names and terms, automatic name hints | up to 20 | unlimited |
| Mic mute hotkey ⌃⌥M | ✓ | ✓ |
| Floating subtitles over any call or video | | ✓ |
| Prompter: suggested replies to the other person | | ✓ |
| Tasks across meetings, reports for a day / week / month | | ✓ |
| Knowledge base from your documents | | ✓ |
| Export (PDF, Word, Markdown, email) | | ✓ |
| Access for AI assistants (MCP) | | ✓ |
| Whisper cross-check of live transcription | | ✓ |
| Model choice: accurate Whisper, Gemma E4B, LM Studio, cloud with your key | | ✓ |
| Automatic call recording, custom hotkeys, statistics | | ✓ |

**Pro:** a 14-day free trial (no subscription, no card), then **$59.99 once** (Pro for life) or **$4.99 / month** or **$39.99 / year**. Meetings recorded during the trial and recordings shorter than 5 minutes don't count toward the 10 full summaries. Full summaries you already have stay forever, and with Pro you can make a full summary for older meetings too. Prices may vary by country; the App Store shows the final price. Subscriptions renew automatically until cancelled in your App Store account settings.

## Requirements
Mac with Apple silicon (M1 or later), macOS 26 or later. Models for translation and summaries are downloaded on first use (about 3 GB); the accurate Whisper model is an optional extra download.

## Documents
[Privacy policy](PRIVACY) · [Terms of use](EULA) · [Third-party components](THIRD_PARTY_NOTICES)

---

## По-русски

**RichMeet: Рабочая память.** Ваша работа, запомненная приватно. Каждая встреча превращается в конспект, задачи и ответы, а созвоны на другом языке переводятся вживую. Всё на вашем Mac, без бота в звонке.

{% if site.appstore_url != "" %}<a class="rm-store" href="{{ site.appstore_url }}">Загрузить в Mac App Store</a>{% else %}<span class="rm-store soon">Скоро в Mac App Store</span>{% endif %}

- **Спросите что угодно о своих встречах.** В ответе точная цитата и ссылка на встречу или документ, откуда она взята.
- **Ни одно обещание не потеряется.** Решения, задачи, исполнители и сроки из всех встреч в одном списке, просроченные подсвечены, плюс отчёты за день, неделю и месяц.
- **Ничего не покидает ваш Mac. Даже ИИ.** Распознавание речи, конспекты и перевод работают на вашем Mac. Без учётной записи, без облака, без бота в звонке.
- **Понимайте любой созвон вживую.** Живой перевод без лимита минут, бесплатно, на английском, русском и тайском, а также на других языках, которые поддерживает ваш Mac, режим «Авто» для разговора на двух языках.
- **Имена и термины без ошибок.** Словарь подсказывает самому распознаванию, а не правит текст потом. А ваше имя, собеседников с прошлых встреч и событие из Календаря RichMeet знает и так.
- **Подскажет, что ответить.** Суфлёр предлагает три коротких ответа на языке собеседника с переводом: вы не только понимаете, но и отвечаете.

<div class="rm-shots">
<img src="screenshots/ru/01-ask.jpg" alt="Вопросы по встречам">
<img src="screenshots/ru/02-tasks-reports.jpg" alt="Задачи и отчёт за неделю">
<img src="screenshots/ru/03-private-summary.jpg" alt="Конспект встречи на вашем Mac">
</div>

### Словарь имён и терминов
Ошибки в именах, названиях компаний и терминах — самая частая жалоба на расшифровки встреч. Большинство приложений правят их потом, если правят вообще. RichMeet передаёт ваши слова подсказками распознаванию речи, поэтому они сразу слышатся правильно. Их достаточно перечислить один раз — в двух простых таблицах:

- **Имена и термины** — подсказки распознаванию Apple и Whisper; укажите перевод (удержание → retention), и модель переведёт термин так, как нужно вам;
- **Исправления распознавания** — «как распознано → как правильно» (атлос → Атлас): исправляются в живой расшифровке автоматически;
- **Без набора вручную:** выделите слово или фразу в расшифровке и выберите «Исправить», «В словарь» или «Исправление распознавания» — заодно поправится и прошлая встреча;
- **Подсказки, которые не надо писать:** ваше имя, имена собеседников с прошлых встреч, название и участники события из Календаря добавляются сами;
- конспекты, отчёты и ответы сохраняют ваше написание.

До 20 записей в словаре бесплатно (обе таблицы вместе), в Pro — без ограничений.

### Во время созвона
- **Живой перевод** в окне приложения или **плавающими субтитрами** поверх Zoom, Teams, Meet и любого видео. Субтитры прокручиваются плавно, как телевизионные, без скачков.
- **Суфлёр:** по последним репликам и материалам проекта RichMeet предлагает три коротких ответа на языке собеседника с переводом. Щелчок — скопировать; можно написать свой ответ и получить перевод.
- **Любое приложение для звонков:** Zoom, Microsoft Teams, Google Meet, Slack, Webex, FaceTime, Telegram, WhatsApp, Signal, Discord, Телемост и многие другие, а также звонки в любом браузере. RichMeet сам замечает начало и конец звонка.
- **Выключить свой микрофон для RichMeet — ⌃⌥M** из любого приложения: ваша речь перестаёт записываться и переводиться, собеседники — нет. Видно в строке меню и на плашке записи.
- **Подключиться и записать одним нажатием:** за минуту до встречи из Календаря RichMeet предложит «Подключиться и записать». Откроется ссылка Zoom, Meet, Teams или Телемоста из события, начнётся запись, а через несколько секунд после конца звонка она остановится сама.
- Если вы заговорили при выключенном для RichMeet микрофоне, он подскажет.
- Без настроек звука: микрофон выбирается сам, AirPods не «перехватываются».
- **Всегда под рукой:** правый щелчок по иконке в Dock — записать, остановить и получить конспект или включить живой перевод; ⌘R — запись из любого места приложения, красная точка на иконке показывает, что идёт запись. RichMeet может открываться при входе в систему.

### Приватность
Распознавание речи (Apple, на устройстве), перевод (переводчик Apple или встроенная модель) и конспекты работают на вашем Mac. Без учётной записи, без аналитики, записи никуда не отправляются. RichMeet слушает звук Mac, поэтому одинаково работает с любым приложением для созвонов и с видео, и в звонок никто не добавляется. События Календаря читаются только на Mac и только с вашего разрешения. Облачные модели (Claude, OpenAI, DeepSeek, Kimi) — по желанию и только с вашим API-ключом.

### Органайзер поверх встреч
- Конспект: решения, задачи, исполнители и сроки.
- Сквозные задачи по всем встречам, просроченные подсвечены; отчёты за день, неделю и месяц.
- Вопросы по всем встречам и вашим документам — в ответе цитата нужной фразы, и этот момент записи можно сразу прослушать.
- **Календарь Mac внутри:** будущие созвоны видны рядом с записанными встречами (день, неделя, месяц), с кнопками «Подключиться» и «Записать»; запись получает название события, а за минуту до созвона RichMeet напомнит о нём.
- Проекты, поиск, заметки, экспорт в PDF, Word и Markdown.
- Доступ для ИИ-помощников (MCP): Claude и другие помощники читают ваши встречи локально, только чтение.

<div class="rm-shots">
<img src="screenshots/ru/04-subtitles-over-call.jpg" alt="Плавающие субтитры поверх созвона">
<img src="screenshots/ru/05-prompter.jpg" alt="Суфлёр">
<img src="screenshots/ru/06-calendar.jpg" alt="Календарь">
<img src="screenshots/ru/07-glossary.jpg" alt="Словарь имён и терминов">
</div>

### Сравнение
По категориям продуктов, как они обычно устроены (отдельные продукты отличаются).

<table class="rm-cmp">
<tr><th></th><th>RichMeet</th><th>Облачные сервисы заметок</th><th>Переводчики-субтитры</th><th>Локальные расшифровщики</th></tr>
<tr><td>Живой перевод во время звонка</td><td>✓</td><td>редко</td><td>✓</td><td>—</td></tr>
<tr><td>Подсказки ответа на языке собеседника</td><td>✓</td><td>—</td><td>редко</td><td>—</td></tr>
<tr><td>Конспект, задачи и сроки</td><td>✓</td><td>✓</td><td>—</td><td>иногда</td></tr>
<tr><td>Органайзер: сквозные задачи, отчёты</td><td>✓</td><td>частично, на дорогих тарифах</td><td>—</td><td>—</td></tr>
<tr><td>Обработка на вашем Mac</td><td>✓</td><td>—</td><td>по-разному</td><td>✓</td></tr>
<tr><td>Без бота в звонке</td><td>✓</td><td>часто бот</td><td>✓</td><td>✓</td></tr>
<tr><td>Бесплатно без лимита минут</td><td>✓ живой перевод</td><td>минуты в месяц</td><td>обычно минуты</td><td>по-разному</td></tr>
<tr><td>Словарь, который подсказывает распознаванию</td><td>✓ плюс имена из Календаря и прошлых встреч</td><td>у некоторых</td><td>у некоторых</td><td>у некоторых</td></tr>
</table>

### Бесплатно и Pro

| | Бесплатно | Pro |
|---|:---:|:---:|
| Живой перевод в окне — все языки, без ограничений | ✓ | ✓ |
| Запись, расшифровка и весь архив встреч | ✓ | ✓ |
| Календарь (с событиями Календаря Mac) и поиск | ✓ | ✓ |
| Полный конспект: решения, задачи, исполнители, сроки | первые 10 встреч, дальше краткий итог | все встречи |
| «Спросить» по всем встречам | 10 вопросов на пробу | без ограничений |
| Словарь имён и терминов, автоматические подсказки имён | до 20 | без ограничений |
| Горячая клавиша микрофона ⌃⌥M | ✓ | ✓ |
| Плавающие субтитры поверх любого созвона и видео | | ✓ |
| Суфлёр: варианты ответа собеседнику | | ✓ |
| Сквозные задачи, отчёты за день / неделю / месяц | | ✓ |
| База знаний из ваших документов | | ✓ |
| Экспорт (PDF, Word, Markdown, почта) | | ✓ |
| Доступ для ИИ-помощников (MCP) | | ✓ |
| Сверка Whisper с живым распознаванием | | ✓ |
| Выбор модели: точный Whisper, Gemma E4B, LM Studio, облако по вашему ключу | | ✓ |
| Автозапись звонков, свои горячие клавиши, статистика | | ✓ |

**Pro:** пробный период 14 дней бесплатно (без подписки и без карты), затем **$59.99 один раз** (Pro навсегда), **$4.99 в месяц** или **$39.99 в год**. Встречи, записанные в пробный период, и записи короче 5 минут в 10 полных конспектов не считаются. Готовые полные конспекты остаются навсегда, а с Pro полный конспект можно сделать и для старых встреч. Цены в разных странах могут отличаться, окончательную цену показывает App Store. Подписка продлевается автоматически, пока её не отменят в настройках учётной записи App Store.

### Требования
Mac на Apple silicon (M1 и новее), macOS 26 или новее. Модели для перевода и конспектов скачиваются при первом использовании (около 3 ГБ); точная модель Whisper — по желанию, отдельной загрузкой.

### Документы
[Конфиденциальность](PRIVACY) · [Условия использования](EULA) · [Сторонние компоненты](THIRD_PARTY_NOTICES)
