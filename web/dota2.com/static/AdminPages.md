Это публичный webpack-чанк сайта dota2.com (чанк 87084, webpackChunkdota_react, около 247 КБ). Внутри три внутренние React-страницы Valve. Сами маршруты прописаны в main.js и висят в публичном роутере без отдельного флага. Данные с них не приезжают сами: страницы ходят в Game Coordinator и webapi, и без внутренней сессии ответ будет ошибкой вроде «GC could not find account details».

1. Досье игрока — /personadetails/:accountid
   Самое содержательное. Грузит persona/showplayerreact/ и собирает карточку, которой пользуются саппорт и античит.

Рейтинг и поведение

Отдельные MMR для ranked и unranked, у обоих есть uncertainty (+/-). У ranked ещё tier-бейдж.
Три скора в одной строке: behavior, comms, trust. Цвет режется порогами 2000 / 4000 / 6000, дефолт behavior — 8000.
Флаги аккаунта: Rank Eligible, Battlecup, Ban Warning, Returning Player, Comms Disruptive.
Категория смурфа: Very Likely → Very Unlikely.
Overperformance хранится битовой маской на последние 32 игры. UI считает popcount и красит: больше 5 — золотой, больше 10 — оранжевый, больше 20 — красный. В каждой игре есть свой overperformance_score: 100 / 175 / 300 — те же три цвета.
Изменение MMR в матче подсвечивается ярче, если скачок ≥ +35 или ≤ -35.
История матчей

Колонки: дата, id, герой, W/L с дельтой MMR, предыдущий MMR, perf, длительность, ranked/unranked, solo/party, режим, K/D/A, золото, 6 предметов, роль (Safe / Off / Mid / S Sup / H Sup). Сверху график Elo из elodatajson.aggregate, две линии — ranked и unranked.

На каждой строке висят служебные метки, если GC их прислал:

[Lvr] — ливер: статус, state flags, game state, lobby state, actions.
репорты с причиной и reporteraccountid. Причины зашиты числами: 2 text abuse, 3 voice, 4 smurf, 5 griefing, 6 cheating, 7 did not play role.
[SUS] — детекты: suspicion enum, игровое время, Data 1, Data 2.
[LP] — лоу-приорити: тип бана и сколько игр накинули.
[GEO], [HW], смена языка. HWID ещё ищется в searchdata.hwid и ведёт на внутренний Steam Support URL.
Если в searchdata.partylowpri стоит флаг, режим рисуется красным как SD (LP) — теневой пул, а не обычный Single Draft.
Баны и связи

До пяти последних банов: тип, старт, конец, длительность, ADMIN или Automated, комментарий. Admin Permanent красится красным.
Отключения до даты: matchmaking, ranked, voice, public text chat.
Предупреждения: exploiter, smurf, cheater, booster, known MMR exploiter, delayed bans. Сами данные UI не раскрывает, только «YES (check V1 Link)».
Из текста бана вытаскивается основной аккаунт: комментарий с Smurf + Main или Streamer + Main, первое число в строке становится ссылкой Main Account / Streamer.
Плюс ссылки Persona V1, Reports, Associates, гильдия, VAC-блок, официальный профиль (реальное имя, роль Core/Support/Offlane/Mid, спонсор, pro, locked) и флаги Tournament Admin / Tournament Broadcaster.
Заодно в свитчах режимов остались старые значения, которых на сайте давно нет: Intro, Halloween, Reverse Captain's Mode, Mid Only, Least Picked, Pool1, Forced Heroes, Balanced Draft, Mutations, TI9 Coaches Challenge. Исходы «не засчитано»: плохая сеть, ливер, краш сервера, матч не стартовал, отмена, suspicious.

2. Песочница Dota Plus — /dotaplustester/...
   Внутренний просмотр модели подсказок. Четыре вкладки: abilities, pregameitems, maingameitemsequence, neutralitems.

На вход везде один и тот же драфт: свой герой, 4 союзника, 5 врагов, позиция (биты 1 / 2 / 4 / 8 / 16), режим (All Draft = 22 по умолчанию, ещё All Pick, Turbo, CM, CD, SD, Hero Pool) и средний MMR (дефолт 2000). Ответ модели один и тот же по форме: backend_response.outputs[].categorical_crossentropy с value и weight. Вес рисуется как проценты.

Abilities — до 30 уже прокачанных скиллов, модель отдаёт следующее умение и вероятность.
Pregame Items — стартовая сборка как value_sequence.
Main Game Items — инвентарь, уже купленное, liked/disliked предметы, Repeat Weight от 0 до 1 (дефолт 0.2), лобби-тип 7. На выходе рекомендуемая последовательность и варианты следующего предмета.
Neutral Items — тир 1–5, отдельно trinkets и enhancements, это два выхода модели. Фильтр предметов eItemFilter: 6.
В обработчиках скиллов остались отладочные console.log('1'), console.log('3') и дальше по номерам. Состояние целиком сериализуется в query string, так что сценарий можно шарить ссылкой.

3. Карточка команды — /teamdetailsv2/:id
   Инструмент менеджера лиги, не публичная страница команды.

Читает IDOTA2Teams/GetSingleTeamInfo, GetRegisteredTeams, GetTeamAuditInformation, GetFanContentStatus, плюс teams/getugcfilelinks/, teams/getpersonaname/ и IDOTA2Fantasy/GetPlayerInfo (оттуда is_pro и имя). Пишет через EditTeamName, AddTeamMember, RemoveTeamMember, SetTeamAdmin, UpdateRegisteredTeamData. В UI это формы «Update Team Information» (имя до 32, тег до 8, аббревиатура до 4), «Add Team Member», «Update Manager Email» и кнопки KICK / MAKE ADMIN у каждого игрока.

Аудит — enum kTRAA_*: регистрация, инвайт, кик, тренер, трансфер команды, смена менеджера, ValveUpdateName / ValveUpdateTeamName, и отдельно kTRAA_Penalty20. Матчи сезона берутся из DPC_DATA плюс захардкоженный список лиг: 19785, 19894, 19890–19893, 19101, 19696, не больше 50.
