# Todos

## Stories

### Routes
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3Aroutes

### Page not found
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3A%22page+not+found%22

### My tasks
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3A%22my+tasks%22

### Completed
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3Acompleted

### Task details
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3A%22task+details%22

### Add new task
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3A%22add+new%22

### Edit task
https://github.com/kovacsandor/todos/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc+label%3A%22edit+task%22

## Visuals
https://photos.app.goo.gl/obv6FBu87Rb4i8zH9

## Site build
https://github.com/kovacsandor/todos/tree/initial-plans

## Endpoints 

```
GET     /api/todos/my-tasks/:from
            Response:
                - todos
                    - dueDate: number
                    - id: string
                    - summary: string
                    - status: string
                    - type: string
```
```
GET     /api/todos/completed/:from
            Response:
                - todos
                    - dueDate: number
                    - id: string
                    - summary: string
                    - status: string
                    - type: string
```
```
POST    /api/todos/new
            Request:
                - todo
                    - description: string
                    - dueDate: number
                    - summary: string
                    - type: string
            Response:
                - todo
                    - id: string
```
```            
GET     /api/todos/:id
            Response:
                - todo
                    - creationDate: number
                    - description: string
                    - dueDate: number
                    - id: string
                    - summary: string
                    - status: string
                    - type: string
```
```         
PUT     /api/todos/:id
            Request:
                - todo
                    - description: string
                    - dueDate: number
                    - summary: string
                    - status: string
                    - type: string
            Response:
                - todo
                    - id: string
```
```         
DELETE  /api/todos/:id
            Response:
                - todo
                    - creationDate: number
                    - description: string
                    - dueDate: number
                    - id: string
                    - summary: string
                    - status: string
                    - type: string
```
