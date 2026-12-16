# To-Do List

**Vanilla JavaScript · Web Storage**

A browser task list with completion controls, deletion and local storage that keeps tasks between visits.

![To-Do List preview](Screenshot.png)

[Layout](index.html) · [Task logic](script.js) · [Styling](style.css)

## Local preview

Run `python -m http.server 8000 --bind 127.0.0.1` from the repository root and open [localhost on port 8000](http://127.0.0.1:8000/).

## Check persistence

1. Add two tasks and mark one complete.
2. Reload the page at the same address to check the saved list.
3. Delete a task and reload again to verify the change.

Tasks live under the `tasks` key in browser storage. Clearing site data removes the saved list. Other browsers and devices have separate lists.
