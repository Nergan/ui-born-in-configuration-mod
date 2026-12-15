<!-- Копия. Источник: agent-profile/tree/minecraft/mods/ui-born-in-configuration-mod/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# UI for Born in Configuration — инструкции для AI-агентов

Аддон Minecraft 1.21.1 только для NeoForge: одно меню настроек с кнопки Config модов Born in Chaos, Born in Configuration и этого аддона. Fabric нет, потому что у этих модов нет Fabric-сборок. Этот перехват чужих кнопок — не шаблон для других модов.

## Опыт

Новые уроки — `agent-profile/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

## Скиллы

Сборка/загрузчик: `agent-profile/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Правила

- Общие правила (поиск, Kotlin, jar, issues, git): `minecraft/mods/AGENTS.md` и `agent-profile/skills/mc-mod-build/SKILL.md`.

CDN: только через `modpacks`; см. `agent-profile/skills/mc-modpack-cdn/SKILL.md`.

## Готово

См. `agent-profile/skills/mc-mod-build/SKILL.md`.

## Локальные инструменты

Kidou/CDN: `agent-profile/skills/mc-modpack-cdn/SKILL.md` и `minecraft/modpacks/AGENTS.md`.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

## Modrinth

На Modrinth у каждой пары версии Minecraft и загрузчика одна версия: самая новая. Релиз снимает прежние версии этого слота и ставит на их место текущий jar.

## Craft Anything

См. `agent-profile/skills/craft-anything/SKILL.md`.

Перехват кнопок Born in Chaos и Born in Configuration — только этот аддон NeoForge 1.21.1. Чужие моды не вскрывать, чтобы скопировать их экраны, и этот перехват не делать шаблоном для других модов. Deep выключен. Fabric-сборку не добавлять: у родителей её нет.
