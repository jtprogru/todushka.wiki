REST API для управления задачами.

## API Endpoints

### Группа todo

Группа управления отдельными задачами.

- `GET /todo` - получить список todo;
- `POST /todo` - создать новый todo;
- `PUT /todo/<:id>` - обновить todo по id;
- `DELETE /todo/<:id>` - удалить todo по id;
- `GET /todo/<:id>` - получить todo по id;

### Группа list

Группа управления списками, в которые входят todo.

- `GET /list` - получить список list;
- `POST /list` - создать новый list;
- `PUT /list/<:id>` - обновить list по id;
- `DELETE /list/<:id>` - удалить list по id;
- `GET /list/<:id>` - получить list по id;

### Группа project

Группа управления проектами, в которые входят list.

- `GET /project` - получить список project;
- `POST /project` - создать новый project;
- `PUT /project/<:id>` - обновить project по id;
- `DELETE /project/<:id>` - удалить project по id;
- `GET /project/<:id>` - получить project по id;

## Models

### Model todo

Список полей для отдельной задачи - todo:
- `id`
- `summary`
- `description`
- `is_done`
- `list_id`

### Model list

Список полей для отдельного списка задач - list:
- `id`
- `summary`
- `description`
- `todo_ids` - список задач `todo`, которые входят в список;
- `project_id`

### Model project

Список полей для отдельного проекта - project:
- `id`
- `summary`
- `description`
- `todo_ids` - список задач `todo`, которые входят в проект;
- `is_done`
- `list_id`
