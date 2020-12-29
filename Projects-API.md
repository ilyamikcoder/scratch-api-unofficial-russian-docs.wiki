API для проектов, собственно да. Все пути здесь начинаются с https://api.scratch.mit.edu/
## `GET /projects/<ID проекта>`
Возвращает [объект проекта](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82) с указанным ID. Если проект не опубликован, [то требуется авторизация от имени его владельца.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
## `PUT /projects/<ID проекта>`
Изменить одно или более свойств проекта. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)

В теле запроса должен быть указан следующий JSON код (не все поля обязательны, но должно быть хотя бы одно):
```
{
    "title": /* Название проекта */
    "instructions": /* Инструкции проекта */
    "description": /* Благодарности проекта */
    "comments_allowed": /* Вкл/выкл комментарии */
}
```
## `GET /projects/<ID проекта>/remixes`
Возвращает список ремиксов проекта в виде [объектов проекта.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82) [Максимально возвращает 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /projects/<ID проекта>/studios`
Возвращает список студий, где присутствует данный проект, в виде [объектов студий.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%A1%D1%82%D1%83%D0%B4%D0%B8%D1%8F) [Максимально возвращает 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /projects/<ID проекта>/loves/user/<никнейм пользователя>`
Проверяет, установлен ли лайк на проект этим пользователем. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userLove": /* Статус лайка (стоит/не стоит) */
}
```
## `POST /projects/<ID проекта>/loves/user/<никнейм пользователя>`
Ставит лайк от имени этого пользователя. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userLove": /* Статус лайка (стоит/не стоит) */
    "statusChanged": /* Поменял ли этот запрос данный статус? */
}
```
## `DELETE /projects/<ID проекта>/loves/user/<никнейм пользователя>`
Убирает лайк от имени этого пользователя. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userLove": /* Статус лайка (стоит/не стоит) */
    "statusChanged": /* Поменял ли этот запрос данный статус? */
}
```
## `GET /projects/<ID проекта>/favorites/user/<никнейм пользователя>`
Проверяет, установлена ли звезда на проект этим пользователем. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userLove": /* Статус звезды (стоит/не стоит) */
}
```
## `POST /projects/<ID проекта>/favorites/user/<никнейм пользователя>`
Ставит звезду от имени этого пользователя. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userFavorite": /* Статус звезды (стоит/не стоит) */
    "statusChanged": /* Поменял ли этот запрос данный статус? */
}
```
## `DELETE /projects/<ID проекта>/favorites/user/<никнейм пользователя>`
Убирает звезду от имени этого пользователя. [Требуется авторизация.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
Возвращает:
```
{
    "projectId": /* ID проекта */
    "userFavorite": /* Статус звезды (стоит/не стоит) */
    "statusChanged": /* Поменял ли этот запрос данный статус? */
}
```
## `GET /projects/count/all`
Возвращает суммарное количество опубликованных проектов на Скретч в этом формате:
```
{
    "count": /* Количество опубликованных проектов */
}
```