# AGENTS.md — bb-plugin-provider-pi-durable

For owner-workspace work, read [Projects Home / AGENTS.md](https://github.com/VanDalkvist/projects-home/blob/main/AGENTS.md) (MAIN-001, Development-first, MOD-001) before planning, editing or reviewing; project-specific rules below apply within that contract.

Operational guidelines and invariants for `bb-plugin-provider-pi-durable`.

This repository inherits the general workspace operating contract in
`/Users/vanya/Projects/AGENTS.md` (parent orchestration authority, native background
subagents under saved policy, bounded timeouts, empirical progress judgment, role
separation, and data preservation). Only plugin-specific release, versioning, dist,
and committer rules are maintained below.

## Hard rules for this repository

⛔ **ALWAYS COMMIT AND PUSH TO MAIN.**
Для этого репозитория (`VanDalkvist/bb-plugin-provider-pi-durable`) ВСЕГДА коммитить и пушить осмысленную работу в ветку `main` без переспроса у Вани. Не оставлять выполненные циклы и изменения висящими локально.

⛔ **The Thin Adapter Invariant (The Four Territories, AP-010 – AP-071).**
Этот репозиторий — тонкий двунаправленный адаптер (GoF Adapter) между Beyond Boundaries IDE и `@earendil-works/pi-durable`.
- Не владеть текстами промптов (извлекать динамически из `@earendil-works/pi-coding-agent`).
- Не изобретать свои UI-компоненты или кастомные FSM-движки.
- Не импортировать утекшие абстракции вне установленных портов.

⛔ **Modularity and File Line Budgets (AP-019).**
Все `.ts` файлы строго < 200 строк (soft limit 150, hard limit 250).

⛔ **Deterministic Testing (AP-028, AP-013).**
Каждый цикл сопровождается честными unit/integration тестами (`npm test`). Запрещены фейковые тесты и замаскированные ошибки.

⛔ **Temporary operator override: ALL NEW SUBTHREADS ON PI.**
Прямое указание Вани 2026-11-05: pi-durable provider пока не обновлён и сломан.
До отдельной отмены ограничения все новые воркеры и ревьюеры запускаются через
`--provider pi --model antigravity/gemini-3.8-flash --reasoning-level high`.
Прежний обязательный догфудинг pi-durable приостановлен. Не возобновлять остановленные
pi-durable-сабы и не подменять этим разрешением установку/перезапуск пользовательского рантайма.

## Subagent Model Policy & Boundary Authority

- **Разделение зон ответственности:**
  - **Beyond Boundaries (BB)** владеет UI настроек (`app.slots.settingsSection`) и сохранением политики через namespaced KV (`subagent.policy.v1`).
  - **Pi** владеет каталогом моделей (`ModelCatalog`, `api.models`), аутентификацией/ключами и вычислением поддерживаемых уровней рассуждений (`getSupportedThinkingLevels`).
  - **Pi Durable** владеет жизненным циклом и выполнением дочерних бесед (`AgentChange`, транзакции `api.commit`, `configure`).
- **Контракт технического воркера:**
  - Минимальный технический worker envelope (`subagent-role.ts`) является разрешённым контрактом инструмента, а не собственной системной persona. Базовый системный промпт извлекается динамически из upstream.
  - Корневой координатор ведёт полный архитектурный цикл (arch loop) и публикацию; нативный воркер выполняет порученный brief в рамках роли, не становясь самостоятельным оркестратором.
  - Модель и reasoning нативного инструмента `subagent` берутся строго из сохранённой политики провайдера (`inherit` или `configured`), а не из model kwargs или жёстко заданных имён в LLM-промпте.

## Release, Versioning, Dist and Mechanical Committer Invariants

General orchestration and delegation rules are governed by `/Users/vanya/Projects/AGENTS.md`. The plugin-specific release, versioning, artifact, and commit pipeline invariants are:

1. **ONE COMMIT = ONE PATCH BUMP:**
   Every release commit must contain exactly one patch bump in that same commit. Never push separate version-only follow-up commits, and never rewrite published git history.
2. **Tracked `dist/` and metadata agreement:**
   The `dist/` build directory is tracked in git and MUST be committed alongside its corresponding source and version bump. `package.json`, `package-lock.json`, and all `dist/` metadata files (app, host, and server `pluginVersion`) must strictly agree on the exact same version string.
3. **Patch reservation order (Two version files BEFORE build):**
   Reserve the patch bump in the TWO version files (`package.json` and `package-lock.json`) BEFORE executing the ordinary build (`npm run build`), because the Beyond Boundaries SDK build embeds `pluginVersion` into generated artifact metadata. The feature author or builder performs the normal build. The mechanical committer then stages the explicitly ready source, tests, and `dist/` alongside those already-bumped version files, committing and pushing WITHOUT performing a second bump.
4. **Strictly mechanical committer scope:**
   The committer role is deliberately mechanical: it performs ONLY version editing (if not pre-bumped), explicit staging of ready files, git commit, and git push. It executes NO tests, compiler/audit/SCC checks, builds, isolated exports/worktrees, extra docs/CHANGELOG/ledger edits, or plugin installs/restarts. Quality, build, and audit checks remain the responsibility of the feature author, independent reviewer, and builder within the arch loop.
5. **Serialized version ownership & WIP isolation:**
   One dedicated committer serializes version and index changes across parallel source writers. Never sweep another author's unfinished or unreviewed WIP into ready commits.
6. **Runtime generation vs source/manifest distinction:**
   Strictly distinguish among source commit, built artifact, installed manifest, loaded UI bundle, and resident host/runner. A version bumped in `package.json` or visible in `bb plugin list` is NOT proof that existing resident sessions have switched to the new runtime.

## Checklist for Updating the Plugin (Обязательный чеклист обновления плагина)

Обязательный протокол для любого агента, выполняющего обновление, переустановку или проверку новой версии `bb-plugin-provider-pi-durable`. Единый источник истины пользовательской инструкции закреплён в [README.md (#updating-the-plugin--existing-threads)](README.md#updating-the-plugin--existing-threads).

> **Область действия:** Данный чеклист регулирует действия агента в репозитории при выполнении задачи обновления. Он не является автоматическим фоновым хуком рантайма BB.

1. **Подготовка (Pre-Update, Drain & Handoff):**
   - До запуска установки прочитать пользовательскую инструкцию в [README.md (#updating-the-plugin--existing-threads)](README.md#updating-the-plugin--existing-threads).
   - Выяснить топологию окружения: desktop-managed локальный рантайм против attached/remote/standalone сервиса, а также определить конкретный процесс-владелец рантайма.
   - **Дренировать пользовательские работы ДО установки:** Убедиться, что завершены активная пользовательская работа, независимые активные ходы и дочерние/фоновые операции. Текущий maintenance-turn самого агента-обновлятора продолжается исключительно для выполнения установки, проверок и handoff (без запуска новой пользовательской работы). Процедура установки/обновления удаляет директорию прежнего кэша, что может сорвать исполняющиеся инструменты.
   - **Осознавать статус собственного рантайма:** Агент, выполняющий обновление, сам исполняется на старом процессе моста. До вызова команды обновления обязательно зафиксировать согласие пользователя на прерывание сессий и сохранить handoff-квитанцию с состоянием задачи.
   - Принудительно останавливать все idle-треды заранее не требуется: достаточно дождаться завершения активной работы.

2. **Проверка активации (Installed/Activated ≠ Resident Switched):**
   - Проверить именно успешную **установку и активацию** новой версии плагина (локальная сборка сама по себе не является активной установкой; подтвердить статус активации через `bb plugin list` или API).
   - Зафиксировать фундаментальный инвариант: **активация новой версии не переключает запущенный рантайм в существующих resident-тредах** из-за платформенного удержания `processKey` в BB Core ([BB issue #4942](https://github.com/get-bb/bb/issues/4942)).
   - Запрещено объявлять об успешном переключении работающих тредов на новую версию только на основании вывода `bb plugin list` или `package.json` на диске. Чётко уведомить пользователя: плагин успешно активирован, но существующие сессии продолжают работать на прежнем процессе до перезапуска рантайма.

3. **Согласование перезапуска и безопасность (Safety Gate):**
   - Категорически запрещено автоматически закрывать приложение (Quit), убивать процессы или принудительно прерывать пользовательские сессии без явного подтверждения на каждое действие.
   - Для desktop-managed рантайма: запросить у пользователя согласованный полный выход через **Cmd+Q** (на macOS) и повторный запуск.
   - Для remote/attached/standalone хостов: согласовать перезапуск конкретного процесса/сервиса, владеющего host-daemon (или всего стека, если они связаны), с оператором хоста; отдельный перезапуск только API-сервера недостаточен.
   - Если перезапуск отложен пользователем, зафиксировать честный статус `restart: pending`.
   - Напомнить пользователю, что текущая сессия агента-обновлятора также будет завершена при выходе из приложения или перезапуске хост-демона.

4. **Верификация после перезапуска (Post-Restart Verification):**
   - При возобновлении диалога на следующем сообщении в существующем треде проверить фактическую версию и источник рантайма доступными read-only средствами (когда они доступны).
   - Если надёжная верификация поколения рантайма недоступна через открытые интерфейсы, честно зафиксировать: `active runtime generation unverified`.
   - В итоговом отчёте раздельно указывать три статуса:
     - `installed`: [версия / коммит]
     - `restart`: [completed / pending / skipped]
     - `runtime verified`: [verified / unverified]

## Roadmap & Slices
- Roadmap & Divergences: `docs/superpowers/plans/2026-10-07-arch-improvement-master-plan-pi-durable-parity.md`
- PRD & Territories: `docs/superpowers/specs/2026-10-07-prd-pi-durable-territory-ownership-and-decoupling.md`
- Ledger: `docs/arch-improvement/ledger.md`
