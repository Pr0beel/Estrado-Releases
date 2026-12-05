# ESTRADO — установщик модов для World of Tanks

Установщик модов: сам находит папку игры, показывает каталог модов с картинками и описаниями, проверяет конфликты между модами и ставит выбранное в несколько шагов.

**[Скачать последнюю версию (Estrado_Setup.exe)](https://github.com/Pr0beel/Estrado-Releases/releases/latest/download/Estrado_Setup.exe)** · [все версии](https://github.com/Pr0beel/Estrado-Releases/releases)

Нужно: Windows 10 или 11 и интернет во время установки модов.

## Что нового в v0.0.0.341

- Картинку мода можно открыть на всё окно — просто нажмите на неё.
- В настройках обновления проверяются сами: видно «Установлена последняя версия», рядом кнопка «Проверить ещё раз».
- Нет интернета — кнопка «Начать» серая с подсказкой, а при установке сразу написано, что нет подключения.
- Журнал установки можно прокрутить вверх и спокойно читать — он больше не прыгает вниз.
- Точки после «Установка» бегут по кругу: Установка, Установка., Установка.., Установка...
- Если сайт мода не открывается, в журнале написано почему. Вторая попытка скачать идёт через прокси Windows, если он включён (как в браузере).
- Новая версия сама предлагает закрыть старую, открытую в трее. Раньше установщик просто показывал окно старой версии.

## Что было в v0.0.0.340

- Три бегущие точки (. .. ...) показывают, что установка идёт и программа не зависла.
- **«Командирская камера» отключена**: с ней игра 2.4.2.1 вылетает при запуске. Если мод у вас стоит, Estrado уберёт его при следующей установке. Можно удалить и вручную: файл `CommanderCamera.wotmod` в папке игры `mods\2.4.2.1`. Отдалить камеру можно в PMOD.
- Если сайт автора мода не ответил, Estrado пробует скачать ещё раз.
- Убрана пустая полоска на экране «Готово».

## Что было в v0.0.0.339

- Программа больше не «тупит» первые секунды после запуска: проверка обновлений идёт в фоне.
- Кнопка «Далее» на шаге с папкой игры больше не зависает. Если игра не нашлась, Estrado сразу предложит выбрать папку.
- Вкладки настроек открываются сразу и больше не путаются, прокрутка стала плавнее.
- XVM: картинки, понятное описание и самая свежая сборка с сайта modxvm.com. После установки — подсказка, как активировать статистику игроков (RU / EU / NA / ASIA).
- Моды скачиваются одновременно — установка стала быстрее.
- Если какой-то мод не установился, это видно отдельной жёлтой строкой на экране «Готово».
- Картинки модов показываются целиком, без обрезки.
- Новые моды в настройках открываются нажатием, значок NEW стоит слева.
- Если запустить установщик ещё раз, он показывает уже открытое окно. Чтобы обновиться со старой версии, сначала закройте её: значок в трее → «Выход».

## Что было в v0.0.0.338

- 19 новых модов: 10 с сайтов модов (медали RTAN, 3D-стили, уязвимые места, позиции на миникарте, звёздное небо, зум, командирская камера, калькулятор пробития, PMOD, Battle Observer) и 9 с wgmods.net.
- Моды скачиваются у авторов прямо во время установки, поэтому сам установщик весит около 7 МБ. Внутри только «Медали RTAN».
- Автообновление: перед установкой Estrado проверяет, не выложил ли автор версию новее, и ставит её.
- **Возможны баги.** Если автор давно не обновлял мод, Estrado подгоняет последнюю версию под вашу версию игры. Такой мод помечается «возможны баги»: в карточке, на шаге «Подтверждение» и в журнале установки.
- Если какой-то мод не скачался, остальные всё равно ставятся, а в конце показывается, что пропущено.
- Недостающие библиотеки модов ставятся сами, старые копии убираются.
- Новое пользовательское соглашение (ниже).

---

## Пользовательское соглашение ESTRADO

Редакция от 5 декабря 2026 года. Тот же текст показывается в программе на шаге «Соглашение».

### 1. Предмет соглашения

Настоящее соглашение заключается между автором программы ESTRADO (далее «Автор») и лицом, которое её использует (далее «Пользователь»). ESTRADO является установщиком (инсталлятором) модификаций для компьютерных игр: программа находит папку игры, скачивает выбранные Пользователем модификации из их источников, при необходимости подгоняет их под установленную версию игры и копирует файлы в папку игры. ESTRADO сама по себе не является модификацией и не изменяет игровой клиент иначе, чем описано в этом соглашении. Нажимая «Далее», Пользователь подтверждает, что прочитал соглашение и принимает его условия полностью. Если Пользователь не согласен хотя бы с одним пунктом, он должен закрыть программу и не использовать её.

### 2. Права на программу

Все права на программу ESTRADO, её код, интерфейс, тексты и графическое оформление принадлежат Автору и защищены. Пользователю предоставляется бесплатное неисключительное право использовать программу по её прямому назначению на своих компьютерах. Запрещается без письменного разрешения Автора продавать программу, распространять её изменённые версии, выдавать её за свою, а также удалять из неё сведения об Авторе.

### 3. Название и логотип ESTRADO

Название ESTRADO и логотип ESTRADO являются результатами интеллектуальной деятельности Автора и охраняются авторским правом. Запрещено без письменного разрешения Автора использовать название и логотип ESTRADO, а также сходные с ними до степени смешения обозначения в любых сторонних продуктах, в том числе в модификациях, сборках модификаций, установщиках, лаунчерах, а также в продуктах для Lesta Games («Мир танков», Lesta Game Center) и Wargaming (World of Tanks, Wargaming Game Center). ESTRADO не связан с Wargaming и Lesta Games, не одобрен ими и не является их официальным продуктом.

### 4. Модификации сторонних авторов

Все модификации в каталоге ESTRADO находятся в свободном доступе и принадлежат их авторам. ESTRADO не присваивает себе права на них: авторство сохраняется и указывается в карточке каждой модификации вместе с источником. Модификации скачиваются во время установки из их источников — с портала wgmods.net, с сайтов-каталогов модов (wotspeak.org, wotsite.net, modland.net) и со страниц авторов на GitHub; лишь несколько модификаций поставляются внутри установщика. Из архива автора берутся только нужные файлы, их содержимое не изменяется. Правообладатель модификации вправе потребовать убрать её из каталога, обратившись к Автору.

### 5. Автоматическое обновление модификаций

Перед установкой ESTRADO проверяет источник модификации: если автор выпустил новую версию, устанавливается она. Если у модификации нет версии для установленной версии игры (автор её больше не обновляет или ещё не обновил), ESTRADO автоматически подгоняет последнюю вышедшую версию под клиент Пользователя — кладёт её файлы в папку текущей версии игры. Такая модификация отмечается в карточке, на шаге подтверждения и в журнале установки пометкой «возможны баги». Пользователь понимает и соглашается, что подогнанная модификация может работать неправильно или частично, вызывать ошибки, зависания или вылеты игры, и устанавливает её на свой риск. При проблемах достаточно переустановить моды без неё и дождаться обновления от автора.

### 6. Поддерживаемые игры и совместимость

ESTRADO разработан для игры World of Tanks (Wargaming). В дальнейшем планируется поддержка игры «Мир танков» (Lesta Games). Пользователь понимает и соглашается, что клиенты этих игр различаются и некоторые модификации могут работать только в одной из них, не работать одновременно с обеими версиями или перестать работать после обновления игры. Модификация, которую нельзя установить (например, распространяемая только в виде .exe), отмечается в списке как недоступная.

### 7. Поиск папки игры

Пользователь даёт согласие на автоматическое сканирование накопителей компьютера и записей реестра Windows с целью найти корневую папку игры и правильно установить модификации. При поиске программа только читает названия папок и файлов. Найденные сведения не передаются третьим лицам и используются только для установки.

### 8. Интернет и конфиденциальность

Для показа каталога и установки модификаций нужно подключение к интернету. ESTRADO обращается к порталу wgmods.net, к сайтам и страницам авторов, где хранятся файлы модификаций, к GitHub и к Google Диску. Скачанные архивы сохраняются во временную папку и удаляются после установки. Если источник модификации недоступен, эта модификация не устанавливается, а остальные устанавливаются как обычно. ESTRADO не собирает и не передаёт персональные данные, логины, пароли и данные игрового аккаунта. Выбранные модификации, путь к игре и настройки хранятся только на компьютере Пользователя.

### 9. Изменение файлов игры

По выбору Пользователя программа может очистить папки **mods** и **res_mods**, сделать их резервную копию и очистить кэш игры. Перед удалением файлов программа запрашивает отдельное подтверждение. Ответственность за выбор режима очистки несёт Пользователь.

### 10. Правила игры

Пользователь самостоятельно отвечает за соблюдение правил и лицензионных соглашений Wargaming и Lesta Games. В каталог не включаются модификации из официальных списков запрещённых, однако правообладатели игр вправе в любой момент изменить правила или запретить конкретную модификацию.

### 11. Отказ от гарантий

Программа и модификации предоставляются «как есть», без каких-либо гарантий. Автор не отвечает за сбои игрового клиента, ошибки модификаций (в том числе подогнанных под версию игры автоматически), потерю данных, блокировку аккаунта и иные последствия использования программы и модификаций, а также за работу и содержимое сторонних сайтов и серверов.

### 12. Заключительные положения

Автор вправе изменять это соглашение. Новая редакция показывается при запуске программы и действует с момента её принятия. Текст соглашения также опубликован на странице проекта на GitHub (github.com/Pr0beel/Estrado-Releases). Редакция от 5 декабря 2026 года. World of Tanks и Wargaming — товарные знаки Wargaming Group Limited, «Мир танков» — товарный знак Lesta Games; все упомянутые товарные знаки принадлежат их владельцам.

---

## ESTRADO User Agreement (English)

Version of December 5, 2026. The same text is shown in the program at the «Agreement» step.

### 1. Subject

This agreement is made between the author of ESTRADO (the "Author") and the person using it (the "User"). ESTRADO is an installer of modifications for computer games: it finds the game folder, downloads the modifications chosen by the User from their sources, adapts them to the installed game version when needed and copies the files into the game folder. ESTRADO itself is not a modification and does not change the game client other than as described in this agreement. By pressing "Next" the User confirms having read this agreement and accepts it in full. If the User disagrees with any provision, they must close the program and not use it.

### 2. Rights to the program

All rights to ESTRADO, its code, interface, texts and artwork belong to the Author and are reserved. The User is granted a free, non-exclusive right to use the program for its intended purpose on their own computers. Without the Author’s written permission it is prohibited to sell the program, distribute modified versions of it, present it as one’s own work or remove the Author’s information from it.

### 3. ESTRADO name and logo

The ESTRADO name and logo are works of the Author protected by copyright. Without the Author’s written permission it is prohibited to use the ESTRADO name and logo, or confusingly similar designations, in any third-party products, including modifications, modpacks, installers and launchers, as well as products for Lesta Games ("Mir Tankov", Lesta Game Center) and Wargaming (World of Tanks, Wargaming Game Center). ESTRADO is not affiliated with, endorsed by or an official product of Wargaming or Lesta Games.

### 4. Third-party modifications

All modifications in the ESTRADO catalog are freely available and belong to their authors. ESTRADO claims no rights to them: authorship is kept and shown on each modification’s card together with its source. Modifications are downloaded during installation from their sources — the wgmods.net portal, mod catalog sites (wotspeak.org, wotsite.net, modland.net) and the authors’ GitHub pages; only a few modifications are bundled with the installer. Only the needed files are taken from the author’s archive and their contents are not changed. The rights holder of a modification may ask the Author to remove it from the catalog.

### 5. Automatic updating of modifications

Before installing, ESTRADO checks the modification’s source: if the author has released a newer version, that version is installed. If a modification has no version for the installed game version (the author no longer updates it or has not updated it yet), ESTRADO automatically adapts the latest released version to the User’s client by placing its files in the folder of the current game version. Such a modification is marked "bugs possible" on its card, on the confirmation step and in the installation log. The User understands and agrees that an adapted modification may work incorrectly or partially and may cause errors, freezes or game crashes, and installs it at their own risk. If problems occur, it is enough to reinstall the mods without it and wait for an update from the author.

### 6. Supported games and compatibility

ESTRADO is developed for World of Tanks (Wargaming). Support for "Mir Tankov" (Lesta Games) is planned. The User understands and agrees that the clients of these games differ and that some modifications may work in only one of them, may not work with both versions at the same time, or may stop working after a game update. A modification that cannot be installed (for example, one distributed only as an .exe) is marked as unavailable in the list.

### 7. Game folder search

The User consents to automatic scanning of the computer’s drives and Windows registry entries in order to find the root folder of the game and install modifications correctly. During the search the program only reads folder and file names. The information found is not shared with third parties and is used only for installation.

### 8. Internet and privacy

An internet connection is needed to show the catalog and install modifications. ESTRADO connects to the wgmods.net portal, to the authors’ sites and pages hosting the modification files, to GitHub and to Google Drive. Downloaded archives are saved to a temporary folder and deleted after installation. If a modification’s source is unavailable, that modification is not installed and the others are installed as usual. ESTRADO does not collect or transmit personal data, logins, passwords or game account data. Selected modifications, the game path and settings are stored only on the User’s computer.

### 9. Changes to game files

At the User’s choice the program can clean the **mods** and **res_mods** folders, back them up and clear the game cache. Before deleting files the program asks for a separate confirmation. The User is responsible for the chosen cleanup mode.

### 10. Game rules

The User is solely responsible for complying with the rules and license agreements of Wargaming and Lesta Games. Modifications from official lists of prohibited mods are not included in the catalog, but the game rights holders may change the rules or ban a particular modification at any time.

### 11. Disclaimer

The program and the modifications are provided "as is", without any warranties. The Author is not liable for game client failures, errors in modifications (including those adapted to the game version automatically), data loss, account suspension or any other consequences of using the program and the modifications, nor for the operation and content of third-party websites and servers.

### 12. Final provisions

The Author may change this agreement. A new version is shown when the program starts and takes effect once accepted. The text of the agreement is also published on the project page on GitHub (github.com/Pr0beel/Estrado-Releases). Version of December 5, 2026. World of Tanks and Wargaming are trademarks of Wargaming Group Limited, "Mir Tankov" is a trademark of Lesta Games; all trademarks mentioned belong to their respective owners.
