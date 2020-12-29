Эта страница описывает API для работы с пользователями.
Все пути здесь начинаются с https://api.scratch.mit.edu.

## `GET /users/<имя пользователя>`
Получить информацию о пользователе. Возвращает [объект пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C)
## `GET /users/<имя пользователя>/projects`
Возвращает список опубликованных пользователем проектов. Обратите внимание: этот путь возвращает проекты, начиная с самого старого - используйте [`offset`](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0) чтобы найти более свежие проекты.

Возвращает список [объектов проектов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82) Может вернуть максимум 40 результатов за запрос.
## `GET /users/<имя пользователя>/projects/<ID проекта>`
Возвращает [объект проекта](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82) с указанным ID, который создан этим пользователем.
## `GET /users/<имя пользователя>/studios/curate`
Возвращает список [объектов студий](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%A1%D1%82%D1%83%D0%B4%D0%B8%D1%8F), которые курируются этим пользователем. [Возвращает максимум 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/favorites`
Возвращает недавнее избранное этого пользователя в виде [объектов проектов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82) [Возвращает максимум 40 результатов за запрос.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/followers`
Возвращает список подписчиков этого пользователя в виде [объектов пользователей.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C) [Возвращает максимум 40 результатов за запрос.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/following`
Возвращает список подписок этого пользователя в виде [объектов пользователей.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C) [Возвращает максимум 40 результатов за запрос.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/following/studio/projects`
Возвращает список недавних проектов (в виде [объектов](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82)), опубликованных в студиях, на которые подписан этот пользователь. [Требуется авторизация от имени этого пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F) 
## `GET /users/<имя пользователя>/following/users/activity`
Возвращает список [объектов событий](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%A1%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B5-%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D0%B8), которые отображаются на главной странице в блоке "Что происходит?" у этого пользователя. [Требуется авторизация от имени этого пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F) [Возвращает максимум 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/messages`
Возвращает список [объектов сообщений](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B5) в почтовом ящике этого пользователя (и прочитанные, и непрочитанные). [Требуется авторизация от имени этого пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F) [Возвращает максимум 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
## `GET /users/<имя пользователя>/messages/count`
Возвращает количество непрочитанных сообщений у этого пользователя в таком формате:
```
{
    "count": /* Количество непрочитанных сообщений */
}
```
## `POST /users/<имя пользователя>/projects/<ID проекта>/view`
Помечает указанный проект как просмотренный (увеличивает его счетчик просмотров единожды для каждого аккаунта). [Требуется авторизация от имени этого пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)