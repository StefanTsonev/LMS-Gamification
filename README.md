# LMS — Gamification Business Requirements

## Съдържание

- [1. Цел на документа](#1-цел-на-документа)
- [2. Business problem](#2-business-problem)
- [3. Цели и non-goals](#3-цели-и-non-goals)
- [4. Основни принципи от проучването](#4-основни-принципи-от-проучването)
- [5. Четирите типа играчи](#5-четирите-типа-играчи)
- [6. Съществуващи модели и ограничения](#6-съществуващи-модели-и-ограничения)
- [7. Feature requirements](#7-feature-requirements)
  - [GF-01: Personal Learning Goal](#gf-01-personal-learning-goal)
  - [GF-02: Course Journey & Milestones](#gf-02-course-journey--milestones)
  - [GF-03: Next-Step Missions](#gf-03-next-step-missions)
  - [GF-04: Meaningful Achievements & Feedback](#gf-04-meaningful-achievements--feedback)
  - [GF-05: Comeback & Recovery](#gf-05-comeback--recovery)
  - [GF-06: Social Support & Group Goals](#gf-06-social-support--group-goals)
  - [GF-07: Opt-in Continuity](#gf-07-opt-in-continuity)
  - [GF-08: Micro-Competition](#gf-08-micro-competition)
- [8. Live срещу self-paced — общи правила](#8-live-срещу-self-paced--общи-правила)
- [9. Extension architecture](#9-extension-architecture)
- [10. Метрики](#10-метрики)
- [11. Основни business rules](#11-основни-business-rules)
- [12. MVP](#12-mvp)
- [13. Рискове](#13-рискове)
- [14. Заключение](#14-заключение)

## 1. Цел на документа

Документът описва бизнес изискванията за геймификация на LMS платформа:

- какъв проблем решава системата;
- основните принципи на решението;
- What, Why и How за всеки feature;
- разликите между live и self-paced курсовете;
- как решението разширява платформата, без да променя съществуващите модели;
- как ще бъде измерен резултатът;
- как AI се използва в работния процес.

---

## 2. Business problem

Основният проблем е високото отпадане между записването и успешното завършване на курса.

Записването само по себе си не означава реален ангажимент. След началния интерес потребителят може:

- да не започне курса;
- да не вижда ясна следваща стъпка;
- да възприема крайната цел като твърде далечна;
- да загуби ритъм след пропуснат урок или live сесия;
- да не усеща, че напредва;
- да няма достатъчно обратна връзка или подкрепа;
- да не разбира практическата стойност на курса.

### Problem statement

> Курсистите не получават достатъчно ясна и мотивираща последователност от действия, която да превърне първоначалния интерес в устойчив учебен напредък и завършване.

### Желано поведение

Системата трябва да помага на курсиста да извършва **следващото смислено учебно действие**, докато достигне успешно завършване.

Смислено действие е например:

- започнат или завършен урок;
- изпълнена задача;
- участие в live сесия;
- преминат assessment;
- наваксан пропуснат материал;
- достигнат учебен milestone.

Login, page view или време в платформата не са достатъчни сами по себе си.

---

## 3. Цели и non-goals

### Основна цел

Да се увеличи course completion rate, без да се намалява качеството на обучението или изискванията за успешно завършване.

### Подцели

- Повече потребители да започват първия урок.
- Повече курсисти да достигат междинните етапи.
- Да се намали отпадането след прекъсване.
- Потребителят винаги да разбира докъде е стигнал и какво следва.
- Да се подкрепят автономността, компетентността и принадлежността.
- Live и self-paced курсовете да имат справедливи и различни правила.

### Non-goals

- Превръщане на цялата платформа в игра.
- Награждаване на login и безцелна активност.
- Глобална класация между всички потребители.
- Virtual currency, rewards shop или loot boxes.
- Наказателни streak механики.
- Промяна на правилата за assessments и certificates.
- Задължително добавяне на AI feature в продукта.
- Замяна на доброто съдържание и преподавателската подкрепа.

---

## 4. Основни принципи от проучването

### 4.1. Геймификацията не е Points, Badges и Leaderboards

Тези елементи могат да показват резултата, но не създават сами по себе си смислено преживяване. Ако награждаваме грешното действие, курсистът може да започне да гони наградата вместо знанието.

### 4.2. Progress и mastery са по-важни от активността

Потребителят трябва да вижда, че:

- се движи напред;
- става по-добър;
- усилието му има резултат;
- следващата цел е достижима.

### 4.3. Голямата цел трябва да се раздели на малки победи

„Завърши курса“ е далечна цел. „Завърши следващия урок“ е конкретно и постижимо действие.

### 4.4. Autonomy подкрепя ангажираността

Предоставените материали поставят autonomy сред факторите за по-силна ангажираност. Затова курсистът трябва да има избор върху темпото, личната цел и част от задачите, когато учебният формат го позволява.

### 4.5. Обратната връзка трябва да бъде незабавна и човешка

След реално постижение системата трябва да покаже какво е постигнато и какво следва, а не само техническо съобщение.

### 4.6. Social support допълва competition

Предоставените материали показват, че kudos, общи цели и малки групи могат да създадат принадлежност и устойчива мотивация. Затова social support е основният подход, а competition се използва само като ограничена и доброволна механика.

### 4.7. Прекъсването не трябва да означава провал

Потребителят трябва да може лесно да се върне, без да губи прогрес и без да бъде засрамван.

### 4.8. Какво показва проучването за дизайна на LMS

Практическата граница е ясна: полезната геймификация свързва лична цел, видим progress, кратък feedback loop и социална подкрепа с реални учебни резултати. Механика, която увеличава действията в платформата, но не подпомага mastery или завършването, не трябва да бъде част от решението.

### Единен продуктов принцип

> Превръщаме курса от една далечна задача в поредица от лично избрани, видими и социално подкрепени малки победи.

---

## 5. Четирите типа играчи

Моделът на Bartle първоначално е създаден за играчи в MUD среди. Тук той се използва само като design heuristic, а не като твърда класификация. Един човек може да проявява различно поведение в различни курсове.

| Тип | Основна мотивация | Подходящи елементи |
|---|---|---|
| **Achievers** | Напредък, mastery, завършване | Milestones, achievements, assessments, progress |
| **Socializers** | Принадлежност и взаимодействие | Kudos, групови цели, live cohorts |
| **Explorers** | Избор и откриване | Optional missions, bonus content, различни learning paths |
| **Competitors/Killers** | Състезание и сравнение | Personal best, team challenges, micro-leaderboards |

Решението се фокусира най-силно върху Achievers и Socializers, защото те са най-пряко свързани с напредъка и завършването. Explorers получават избор и допълнителни пътища, а competitive механиките се използват ограничено и доброволно.

---

## 6. Съществуващи модели и ограничения

Предоставените модели вече съдържат част от необходимата информация:

| Модел | Полезна информация |
|---|---|
| `User` | Enrollments, успешно завършени курсове и програми, certificates |
| `Course` | Curriculum, prerequisites и course structure |
| `CourseInstance` | `isLive`, curriculum, lesson completion, enrolled users, assessments и schedule |
| `Program` | Подредени курсове, prerequisites и progress |
| `Certificate` | Официално доказателство за завършване |
| `Survey` | Участие и обратна връзка |
| `Seminar` / `SeminarInstance` | Сходен модел за scheduled learning |

`CourseInstance.isLive` определя дали конкретното провеждане е live или self-paced.

### Source of truth

- Enrollment остава в съществуващите User/CourseInstance relationships.
- Lesson completion остава в `CourseInstance.curriculum.lessons.completedBy`.
- Course completion остава в съществуващата бизнес логика.
- Certificate остава официалният документ за завършване.
- Gamification слоят не може сам да присъжда certificate или да променя академичен резултат.

### Липсващи сигнали

Чрез новите модели трябва да се покрият:

- course started;
- personal goal;
- live attendance, който не присъства като проследим сигнал в предоставените модели;
- missions;
- milestones и achievements;
- inactivity и comeback;
- kudos и group goals;
- gamification event history.

---

## 7. Feature requirements

### Връзка между основните features

Основният learning loop е:

`Personal Learning Goal → Course Journey → Next-Step Mission → Achievement & Feedback → следваща стъпка`

**Comeback & Recovery** връща курсиста в loop-а след прекъсване. **Social Support**, **Opt-in Continuity** и **Micro-Competition** са допълващи и доброволни механики.

### GF-01: Personal Learning Goal

#### What

При започване курсистът избира лична цел, предпочитан ритъм и по желание reminders.

#### Why

Това превръща пасивното записване в по-съзнателен ангажимент и свързва курса с личен purpose.

#### How

- Потребителят посочва какво иска да постигне.
- При self-paced курс избира седмично темпо и предпочитани дни.
- При live курс планът се съобразява със съществуващия schedule.
- Целта може да бъде редактирана или поставена на пауза.
- Промяната не изтрива натрупания progress.
- Enrollment и типът на курса се четат от съществуващите User/CourseInstance relationships и `CourseInstance.isLive`; личната цел и ритъмът се пазят само в нов `GamificationProfile`.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Свободен ритъм и срок | План около фиксираните сесии |
| Лична седмична цел | Preparation и follow-up goal |
| Възможност за промяна на темпото | Графикът на курса не се променя |

---

### GF-02: Course Journey & Milestones

#### What

Визуален learning path показва структурата на курса, завършените етапи, текущата позиция и най-близкия milestone.

Примерни milestones:

- започнат курс;
- завършен първи урок;
- достигнат междинен етап;
- успешно преминат assessment;
- завършен курс.

#### Why

Според предоставените материали видимият незавършен прогрес може да насърчи потребителя да продължи и да направи крайната цел по-разбираема и достижима.

#### How

- Progress се изчислява от реално завършените уроци и успешно преминатите assessments.
- Показват се completed, current и upcoming steps.
- Подчертава се една ясна next action.
- Gamification progress не заменя официалната completion логика.
- Lesson completion се чете от `CourseInstance.curriculum.lessons.completedBy`, а assessment и course completion — от съществуващата бизнес логика; новият слой изгражда само `GamificationProgress`.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Следващ достъпен урок | Следваща планирана сесия или задача |
| Progress по curriculum | Progress спрямо schedule и requirements |
| Без наказание за по-бавно темпо | Няма „пропуск“ в ден без сесия |

---

### GF-03: Next-Step Missions

#### What

Малки и конкретни задачи, които насочват курсиста към следващото смислено действие.

Примери:

- „Завърши първия урок“;
- „Направи knowledge check“;
- „Подготви се за следващата сесия“;
- „Навакса пропуснатия материал“.

#### Why

Mission превръща далечната цел в близко и постижимо действие и намалява отлагането.

#### How

- Системата използва `CourseInstance.curriculum`, `CourseInstance.isLive`, schedule, `GamificationProgress` и personal goal от `GamificationProfile`.
- Показва една primary mission и ограничен брой optional missions.
- Mission се завършва само след проверено учебно действие.
- След completion се показва следващата подходяща стъпка.
- Правилата се пазят в `MissionDefinition`, а състоянието на конкретната mission — в `UserMission`.

**Mission lifecycle:** `Available → Active → Completed / Expired / Cancelled`. Преходът към `Completed` е възможен само след валидиран event.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Missions според личния ритъм | Preparation, attendance и follow-up |
| Гъвкави срокове | Съобразяване със schedule |
| Optional exploration tasks | Catch-up mission при пропусната сесия |

---

### GF-04: Meaningful Achievements & Feedback

#### What

Achievements и кратък визуален feedback отбелязват реален учебен напредък.

Примери:

- завършен първи урок;
- достигнат важен milestone;
- успешно преминат assessment;
- завършен практичен етап;
- успешно завършен курс;
- comeback след прекъсване.

#### Why

Achievement има стойност само когато доказва реално усилие или competence. Незабавният feedback прави малката победа видима и запомняща се.

#### How

- Всяко achievement има ясни и проверими criteria.
- Присъжда се само след потвърден event.
- Показва защо е получено и какво означава.
- По-големите celebrations се пазят за значими milestones.
- Повторен event не създава duplicate achievement.
- Evidence идва от валидираните lesson, assessment и course completion events, а присъденото achievement се пази в `UserAchievement`.

**Achievement lifecycle:** `Criteria defined → Event received → Criteria verified → Awarded once`.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Progress и mastery achievements | Session requirements и group contribution |
| Личен progress feedback | Individual и group feedback |
| Без награда само за скорост | Attendance не се представя автоматично като mastery |

---

### GF-05: Comeback & Recovery

#### What

След прекъсване курсистът получава лесна стъпка за връщане, без да губи предишния си progress.

#### Why

Наказателният подход кара потребителя да усеща, че вече е твърде късно. Recovery механиката намалява психологическата трудност на завръщането.

#### How

- Последната завършена стъпка се чете от `GamificationProgress`, изграден от валидираните completion events.
- Предлага се малка comeback mission.
- Потребителят може да актуализира личната си цел.
- Comeback се отчита след реално учебно действие, не само след отваряне на платформата.
- Използва се позитивен, незасрамващ tone of voice.
- Inactivity се определя спрямо `GamificationProfile` при self-paced курс или schedule в `CourseInstance` при live курс.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Resume, recap или нов ритъм | Catch-up след пропусната сесия |
| Inactivity според личния план | Inactivity според live schedule |
| Без загуба на progress | Няма наказание в дни без сесия |

---

### GF-06: Social Support & Group Goals

#### What

Социален слой с kudos, малки общи цели и подкрепа в рамките на CourseInstance.

#### Why

Усещането за принадлежност и взаимна подкрепа може да мотивира по-устойчиво от глобалната конкуренция.

#### How

- Social scope е конкретният CourseInstance или малка група.
- Kudos се свързва с реално постижение или помощ.
- Всеки Group Goal съдържа target action, participation threshold и deadline.
- Приносът се отчита чрез валидиран GamificationEvent, като един потребител допринася максимум веднъж за едно и също target action.
- Goal-ът се счита за изпълнен при достигане на зададения threshold, а частичният прогрес се показва на групата.
- Участник, който не допринесе, не се наказва и не блокира останалите.
- Участието е optional.
- Прилагат се privacy, moderation и rate limits.
- Участниците и social scope се определят от съществуващия CourseInstance enrollment, а kudos и group goal state се пазят само в новите `Kudos` и `GroupGoal` модели.

Пример: „Предварително зададен дял от live групата да завърши preparation mission преди следващата сесия.“

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Опционални cohorts със сходен старт | Естествена група в CourseInstance |
| Възможност за самостоятелно участие | Team goals около live schedule |
| Без сравнение на несравними темпове | Kudos и group milestones |

---

### GF-07: Opt-in Continuity

#### What

Опционална streak-like механика, базирана на изпълнени седмични цели, а не задължително на поредни календарни дни.

#### Why

Continuity може да подкрепя ритъма, но не трябва да се превръща в страх от загуба.

#### How

- Потребителят сам я активира.
- Избира седмична цел.
- Има pause/freeze.
- Пропускът не изтрива progress.
- Няма shame-based notifications.
- Opt-in настройката и седмичната цел се пазят в `GamificationProfile`, а continuity се извежда в `GamificationProgress` от валидираните meaningful events.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Седмична лична цел | Поредни изпълнени session requirements |
| Избор на учебни дни | Седмица без сесия не прекъсва continuity |

---

### GF-08: Micro-Competition

#### What

Малки и доброволни competitive challenges в рамките на сравнима група.

#### Why

Competition може да мотивира част от потребителите, но глобалната класация е несправедлива и непостижима за мнозина.

#### How

- Scope е конкретен CourseInstance или challenge cohort.
- Всеки challenge задава еднакво meaningful target action за всички участници.
- Ако challenge включва повече от един learning item, те трябва да бъдат предварително определени и сравними по обхват.
- Един learning item може да даде принос само веднъж; повторни отваряния и assessment attempts не носят допълнителен резултат.
- Сравняват се само участници от еднакъв course phase и времеви прозорец.
- Възможни са personal best, teams или предварително дефинирани score tiers вместо глобален ranking.
- При равен резултат участниците споделят една позиция.
- Участието е opt-in.
- Feature се запазва само ако подобрява completion без негативен ефект.
- Cohort membership идва от `CourseInstance`, course phase — от `GamificationProgress`, а challenge configuration и results се пазят в нов `CompetitionChallenge`.

#### Live / self-paced

| Self-paced | Live |
|---|---|
| Сравними start cohorts | Конкретният live CourseInstance |
| Personal best и optional challenges | Team challenges и кратки competitions |
| Без награда само за скорост | Съобразяване с реалния schedule |

---

## 8. Live срещу self-paced — общи правила

| Област | Self-paced | Live |
|---|---|---|
| Ритъм | Избран от курсиста | Определен от schedule |
| Goal | Седмично темпо и срок | Preparation и follow-up |
| Progress | Завършени уроци и успешно преминати assessments | Sessions, tasks и успешно преминати assessments |
| Inactivity | Спрямо личния план | Спрямо планираните сесии |
| Recovery | Resume и recap | Catch-up path |
| Social | Опционален cohort | Естествен CourseInstance cohort |
| Competition | Сравними start groups | Само конкретната live група |

Основно правило:

> Live курсистът не трябва да бъде наказван за ден, в който няма планирана сесия, а self-paced курсистът не трябва да бъде наказван за по-бавно, но устойчиво темпо.

---

## 9. Extension architecture

### Основен подход

Gamification се реализира като отделен слой:

```mermaid
flowchart LR
    A["Closed LMS Models"] --> B["Gamification Events"]
    B --> C["Rules Engine"]
    C --> D["Gamification Models"]
    D --> E["Learner UI and Analytics"]
```

Съществуващите модели остават source of truth. Новият слой само реагира на техните действия и пази собствено gamification състояние.

### Предложени нови модели

| Нов модел | Предназначение |
|---|---|
| `GamificationProfile` | Personal goal, ритъм и настройки за user + CourseInstance |
| `GamificationEvent` | Idempotent history на учебни действия |
| `GamificationProgress` | Read model за progress, milestones и next action |
| `MissionDefinition` | Правила и шаблони за missions |
| `UserMission` | Състояние на конкретна mission |
| `AchievementDefinition` | Criteria за meaningful achievements |
| `UserAchievement` | Получено achievement и evidence |
| `Kudos` / `GroupGoal` | Social support и общи цели |
| `CompetitionChallenge` | Scope, правила и резултати за opt-in micro-competition |

Всички модели използват ObjectId references към съществуващите записи. Не се добавят полета към `User`, `Course` или `CourseInstance`.

### Предложени services

Новите gamification services приемат и валидират events, прилагат правилата за missions, milestones и achievements и обновяват само новите gamification модели. Те могат да четат от затворените LMS модели, но не записват в тях и не променят официалната completion логика.

### Feature traceability

| Feature | Съществуващ source of truth | Нов gamification слой |
|---|---|---|
| Personal Learning Goal | User/CourseInstance enrollment и `CourseInstance.isLive` | `GamificationProfile` |
| Course Journey & Milestones | `CourseInstance.curriculum.lessons.completedBy`, assessments и course completion логика | `GamificationProgress` |
| Next-Step Missions | `CourseInstance.curriculum`, schedule и `isLive` | `MissionDefinition`, `UserMission` и rules service |
| Meaningful Achievements & Feedback | Валидирани lesson, assessment и course completion сигнали | `AchievementDefinition` и `UserAchievement` |
| Comeback & Recovery | Course schedule и последен валидиран progress | `GamificationProfile`, `GamificationProgress` и comeback events |
| Social Support & Group Goals | CourseInstance enrollment | `Kudos` и `GroupGoal` |
| Opt-in Continuity | Course context и валидирани meaningful events | `GamificationProfile` и `GamificationProgress` |
| Micro-Competition | CourseInstance cohort и course phase | `CompetitionChallenge` |

### Основни event types

- `COURSE_ENROLLED`;
- `COURSE_STARTED`;
- `LESSON_COMPLETED`;
- `LIVE_SESSION_ATTENDED`;
- `ASSESSMENT_PASSED`;
- `MISSION_COMPLETED`;
- `USER_REACTIVATED`;
- `COURSE_COMPLETED`;
- `CERTIFICATE_ISSUED`.

Всеки event трябва да има unique idempotency key, за да не се присъждат повторни награди.

`LIVE_SESSION_ATTENDED` е предложен бъдещ gamification event, а не наличен сигнал в затворените модели. Той може да бъде създаден само след определяне на надежден attendance source, например teacher confirmation, meeting integration или learner check-in. До тогава features, които зависят от attendance, остават неактивни.

Inactivity се извежда от липса на валидиран meaningful event спрямо личния план при self-paced курс или спрямо планираните сесии при live курс. Comeback се отчита при първия валидиран meaningful event след такъв период. И двата сигнала се създават в новия gamification слой и не изискват промяна на затворените модели.

---

## 10. Метрики

Метриките са необходими само за проверка дали решението подпомага завършването, а не за измерване на безцелна активност.

- **North Star:** Course Completion Rate.
- **Основен outcome:** Dropout Rate.
- **Основен funnel:** Enrolled → Started → First Meaningful Action → Milestones → Course Completed.
- **Supporting:** start rate, first meaningful action, milestone/mission completion, comeback success и catch-up completion при live курс.
- **Guardrails:** assessment quality, duplicate rewards, opt-out, негативна обратна връзка и разлика между live и self-paced.

Данните се разглеждат отделно за live и self-paced курсове и спрямо CourseInstance. При live курс completion се измерва спрямо края на провеждането и предварително определен grace period, а при self-paced курс — в предварително определен период след enrollment. Резултатът се сравнява със съпоставим baseline.

---

## 11. Основни business rules

- Reward се присъжда само за проверено учебно действие.
- Едно действие не може да даде една и съща награда многократно.
- Gamification не променя academic score или certificate requirements.
- Потребителят не губи learning progress заради inactivity.
- Social и competitive features са optional.
- Не се показват чувствителни assessment резултати публично.
- Notifications имат opt-out, frequency limit и quiet hours.
- Tone of voice е позитивен и професионален.
- Progress не се комуникира само чрез цвят.
- Анимациите поддържат reduced motion.
- Ако gamification услугата е недостъпна, основният учебен процес продължава.

---

## 12. MVP

MVP включва Personal Learning Goal, Course Journey, Next-Step Missions, Meaningful Achievements & Feedback и Comeback & Recovery, заедно с минимално funnel измерване. Social Support, Opt-in Continuity и Micro-Competition остават последващи разширения.

---

## 13. Рискове

| Риск | Решение |
|---|---|
| Наградите изместват ученето | Reward само за meaningful learning |
| Прекалено много features | Малък MVP и постепенно активиране |
| Streak създава натиск | Opt-in, weekly goal и pause |
| Leaderboard демотивира | Само micro-cohorts и експеримент |
| Duplicate actions дават rewards | Idempotent events |
| Live attendance липсва като сигнал | Надежден attendance source преди активиране на зависимите features |
| Gamification прикрива слаб курс | Анализ и на content quality |
| Social abuse | Moderation, privacy и rate limits |

---

## 14. Заключение

Предложението не е система за раздаване на точки. То описва подход, който помага на курсиста да разбира:

- защо учи;
- докъде е стигнал;
- какво е постигнал;
- коя е следващата малка стъпка;
- как да се върне след прекъсване.

Най-важното правило е:

> **Награждаваме реалния учебен напредък, а не активността в платформата.**

---
