# ILS Flight Analysis — правила за разработка

Важи за цялото хранилище. Преди всяка задача прочети [README](README.md), [PROJECT_CONTEXT](PROJECT_CONTEXT.md), актуалния main, версията и отворените PR. Кодът, тестовете и проверената инфраструктура са източник на фактите. Разграничавай CURRENT (реализирано) от TARGET (бъдеща цел). Не представяй планирано като реализирано.

## Работен процес

1. Започни нов branch от актуалния main. Определи дали се засягат основният анализатор, legacy анализаторът, образователните страници или споделените модули. Не прави несвързани поправки.
2. Пази съвместимостта на CSV/KML, знаците и единиците, отделните подходи и двете входни страници. За математически промени първо прочети [ILS-ALGORITHMS](docs/ILS-ALGORITHMS.md) и [DATA-MODEL](docs/DATA-MODEL.md). Никога не калибрирай височина чрез напасване по GP; не представяй траектория като измерване на ILS сигнал.
3. За UI работа прочети [Design system](docs/UI-DESIGN-SYSTEM.md), [UX](docs/UX-SPECIFICATION.md) и [Components](docs/UI-COMPONENTS.md). Запази английския интерфейс и адаптивното оформление.
4. Изпълни проверките в [TESTING](docs/TESTING.md); използвай само синтетични данни. Документирай неизпълнените и причините.
5. PR към main с обхват, тестове, рискове, документи и версия. Изчакай Regression tests за точния head SHA. Сливай само без конфликт, след успешни проверки, при налично разрешение и без заобикаляне на защитите. За рутинни одобрени задачи се изпълнява целият процес; при промяна на формули, координати, допуски, обработка на височини, сигурност, платени услуги или премахване на функции изисквай конкретно одобрение и технически преглед преди merge.
6. След merge провери main, Pages deployment и публичните версии по [DEPLOYMENT](docs/DEPLOYMENT.md). Отчети PR, SHA, версия преди/след, тестове, реален статус на публикуването и ограничения.

## Версии

Единствен източник за двата анализатора: assets/version.js. При runtime release увеличи версията според обхвата и синхронизирай теста за badge и CHANGELOG. Само документация/инструкции без runtime промени: **без увеличение на версията**, без редакция на HTML/JS/CSS, без release tag. Не създавай tag за непроверено публикуване.

## Документационен договор

| Промяна | Прегледай и актуализирай засегнатите документи в същия PR |
|---|---|
| Функционалност | README, PROJECT_CONTEXT, UX-SPECIFICATION, TESTING, CHANGELOG |
| Импорт, модел, геометрия, алгоритъм | DATA-MODEL, ILS-ALGORITHMS, ARCHITECTURE, SECURITY-PRIVACY, TESTING, CHANGELOG |
| UI / responsive | UI-DESIGN-SYSTEM, UX-SPECIFICATION, UI-COMPONENTS, TESTING, CHANGELOG |
| Архитектура, зависимости, хостинг | ARCHITECTURE, README, PROJECT_CONTEXT, SECURITY-PRIVACY, DEPLOYMENT, TESTING, CHANGELOG |
| Версия / release | README, PROJECT_CONTEXT, CHANGELOG, DEPLOYMENT, TESTING |
| Само документация | Засегнатите документи и Unreleased в CHANGELOG при значима промяна |

README е индекс; PROJECT_CONTEXT е текущо състояние и roadmap; подробностите са в docs/. Проверявай относителните линкове и точността спрямо кода. При docs-only diff допускай само Markdown. Не публикувай служебни/поверителни файлове, реални записи, лични данни, credentials или непублични координати; виж [SECURITY-PRIVACY](docs/SECURITY-PRIVACY.md).
