# OpenTodo templates for Unraid

Unraid Community Applications templates for [OpenTodo](https://open-todo.app), the open-source, local-first task manager you host yourself.

| Template | App |
| --- | --- |
| [`templates/opentodo.xml`](templates/opentodo.xml) | OpenTodo: one container, one appdata folder, no required settings |
| [`templates/opentodofamily.xml`](templates/opentodofamily.xml) | [OpenTodoFamily](https://github.com/OpenTodoApp/OpenTodoFamily): chores, shopping and meals for the people you live with, on your OpenTodo |
| [`templates/opentodo-read.xml`](templates/opentodo-read.xml) | [OpenTodo Read](https://github.com/OpenTodoApp/OpenTodoRead): a self-hosted reader |
| [`templates/opentodowall.xml`](templates/opentodowall.xml) | [OpenTodo Wall](https://github.com/OpenTodoApp/OpenTodoWall): pictures, notes, links and tasks side by side, on walls of your own |

Install them from **Apps** in Unraid: search for **OpenTodo**, choose the app and click **Install**. Without Community Applications, add OpenTodo by hand from Unraid's terminal:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-OpenTodo.xml \
  https://raw.githubusercontent.com/OpenTodoApp/opentodo-unraid/main/templates/opentodo.xml
```

then open **Docker → Add Container** and choose **OpenTodo** under *User templates*. The settings, permissions, https and updates are explained in [Running OpenTodo on Unraid](https://github.com/OpenTodoApp/OpenTodo/blob/main/docs/self-hosting/unraid.md).

**Do not edit these files here.** They are published from [`deploy/unraid/upstream/`](https://github.com/OpenTodoApp/OpenTodo/tree/main/deploy/unraid/upstream) in the OpenTodo repository, where every change is checked against the release it names; OpenTodoFamily's from [its own repository](https://github.com/OpenTodoApp/OpenTodoFamily/tree/main/deploy/unraid), Read's from [OpenTodoRead](https://github.com/OpenTodoApp/OpenTodoRead/tree/main/deploy/unraid), and Wall's from [OpenTodoWall](https://github.com/OpenTodoApp/OpenTodoWall/tree/main/deploy/unraid). Report problems in [OpenTodo's issues](https://github.com/OpenTodoApp/OpenTodo/issues).
