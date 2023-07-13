REST API для управления задачами.

## API Endpoints

### Группа todo

Группа управления отдельными задачами.

- `GET /todos` - получить список todo;
- `POST /todos` - создать новый todo;
- `PUT /todos/<:id>` - обновить todo по id;
- `DELETE /todos/<:id>` - удалить todo по id;
- `GET /todos/<:id>` - получить todo по id;

### Группа list

Группа управления списками, в которые входят todo.

- `GET /lists` - получить список list;
- `POST /lists` - создать новый list;
- `PUT /lists/<:id>` - обновить list по id;
- `DELETE /lists/<:id>` - удалить list по id;
- `GET /lists/<:id>` - получить list по id;

### Группа project

Группа управления проектами, в которые входят list.

- `GET /projects` - получить список project;
- `POST /projects` - создать новый project;
- `PUT /projects/<:id>` - обновить project по id;
- `DELETE /projects/<:id>` - удалить project по id;
- `GET /projects/<:id>` - получить project по id;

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
