# Скопируйте модель из APS через Copy Foreign

> Шаг 2 из 3. Создайте редактируемую копию модели, соберите MDB и найдите недостающие зависимости.

[1. Создать проект](../administration/create-plant-project.md) · [2. Скопировать модель](../administration/plant-copy-model.md) · [3. Проверить и открыть в Model](../administration/plant-verify-model.md)

## 1. Выберите способ переноса

| Что нужно сделать | Операция в Admin | Результат |
| --- | --- | --- |
| Редактировать копию готовой модели | **Copy Foreign** — копировать внешнюю базу | Локальная база `DESI`. Пользователь с правом записи может менять её в целевом проекте. |
| Использовать общий каталог или связанную базу | **Include** — подключить внешнюю базу | Ссылка на базу источника с доступом на чтение. |
| Начать проект с пустой модели | **Create… → Master DB** — создать основную базу | Новая `DESI` в вашем проекте. Дальше создайте MDB и добавьте базу в **Current**. |

В этом примере копируем одну базу оборудования, а её прямые зависимости подключаем через **Include**. Готовая модель может ссылаться на каталоги, шаблоны и элементы соседних дисциплин. У другой базы состав ссылок будет своим. [Копирование и подключение баз](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871723.html)

## 2. Создайте владельца и скопируйте базу

Откройте **COD → Admin**. В **Manage → Teams → Create…** создайте команду `COD`. Для обычной рабочей учётной записи проверьте членство в команде, которой принадлежит база. [Команды пользователей](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871712.html)

Откройте **Manage → Database and Extracts → Copy Foreign** и заполните форму.

| Поле формы | Значение в примере |
| --- | --- |
| **Foreign Projects** — исходный проект | `APS` |
| **Access Project as** — учётные данные | Пользователь и пароль **APS** |
| **Foreign Databases** — исходная база | `EQUIPMENT/DESIGN-AREA01-A`, `DESI`, `DBNO 250164` |
| **Target Team** — команда назначения | `COD` |
| **Database Name** — имя копии | `DESIGN-AREA01-A` |

Нажмите **Apply**. В списке баз проекта проверьте имя `COD/DESIGN-AREA01-A`, тип `DESI`, отметку **LOCAL** и номер `250164`.

> **Контрольная точка.** Копия сохраняет исходный номер `DBNO`. В одной MDB допустима только одна база с каждым номером. Для `250164` добавьте в MDB локальную копию. [Правила копирования](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871318.html)

## 3. Соберите первую MDB

1. Откройте **Manage → MDBs → Create…**. Создайте `/ALL` или откройте существующую через **Modify…**.
2. Добавьте `COD/DESIGN-AREA01-A` в **Current** («Текущие»). Поставьте её первой среди баз `DESI`, чтобы она была рабочей базой для модели.
3. В **Command Window** выполните `Q MDB /ALL`. В списке **Current DBS** должна появиться копия. [Создание MDB](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871727.html)

## 4. Получите список зависимостей

В **Command Window** выполните `CHECKOPTION PATCH OFF`, затем `CHECKOPTION EXTERNAL CHECK` и `CHECK DBS COD/DESIGN-AREA01-A`. В отчёте DICE смотрите предупреждения и таблицу **External databases referenced**. Для неизвестных номеров сверяйте `LIST DBS` исходного проекта и его MDB. В нашем примере первая проверка показала **153 неразрешённые ссылки** на четыре базы.

| Источник | База | DBNO | Назначение |
| --- | --- | --- | --- |
| ACP | `MASTER/EQUICATA` | 7014 | Каталог оборудования |
| APS | `EQUI/EQUITMPL` | 7015 | Шаблоны и сборки |
| APS | `PIPING/DESIGN-AREA01-A` | 250132 | Связанные элементы трубопроводов |
| APS | `PPROJECT/CATA` | 250193 | Каталог проекта |

[Отчёт DICE](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871837.html) · [Как устроены APS, AMS и ACP](../administration/sample-projects.md)

[Дальше — подключить зависимости и запустить Model](../administration/plant-verify-model.md)
