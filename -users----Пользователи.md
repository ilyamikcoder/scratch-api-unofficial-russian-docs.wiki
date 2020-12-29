**Эта страница в разработке, и содержит неполную информацию! qwq**

Эта страница описывает API для работы с пользователями.
Все пути здесь начинаются с https://api.scratch.mit.edu.

## `GET /users/<имя пользователя>`
Получить информацию о пользователе. Возвращает [объект пользователя.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C)
## `GET /users/<имя пользователя>/projects`
Возвращает список опубликованных пользователем проектов. Обратите внимание: этот путь возвращает проекты, начиная с самого старого - используйте [`offset`](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0) чтобы найти более свежие проекты.

Возвращает список [объектов проектов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0) Может вернуть максимум 40 результатов за запрос.
## `GET /users/<имя пользователя>/projects/<ID проекта>`
Возвращает [объект проекта](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0) с указанным ID, который создан этим пользователем.
## `GET /users/<имя пользователя>/studios/curate`
Возвращает список [объектов студий](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B#%D0%A1%D1%82%D1%83%D0%B4%D0%B8%D1%8F), которые курируются этим пользователем. [Возвращает максимум 40, по умолчанию 20 результатов.](https://github.com/ilyamikheevcoder/scratch-api-unofficial-russian-docs/wiki/%D0%9B%D0%B8%D0%BC%D0%B8%D1%82%D1%8B-%D0%B8-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BE%D1%82%D1%81%D1%87%D0%B5%D1%82%D0%B0)
