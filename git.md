# Commits
* **feat** – nowa funkcjonalność
* **fix** – poprawka do istniejącej funkcjonalności
* **docs** – zmiany tylko w dokumentacji
* **chore** – zmiany które nie mają wpływu z zawartość kodu źródłowego czy testów (np. aktualizacja paczek)
* **refactor** – zmiany, które nie są zarówno poprawkami jak i nowymi funkcjonalnościami
* **tests** – wszystko co związane z testami (dodawanie, edycja)
* **perf** – zmiany w kodzie usprawniające wydajność,
* **styles** – wszelkiego rodzaju formatorania kodu, białe znaki, przecinki czy brakujące średniki
* **ci** – zmiany na potrzeby CI (konfigi, skrypty),
* **build** – zmiany wpływające na proces builda,
* **revert** – revert ostanich zmian

### Budowa commita
* typ zmiany(WorkItem): opis np. _feat(123): remove AddMember method_
* typ zmiany(obszar): opis np. _feat(customers): remove AddMember method_
* typ zmiany: opis np. _feat: remove AddMember method_

# Commends
* **git status** - list of changed files
* **git add file_name.txt** - add file to stage(commit)
* **git add .** - add all changed/added files to stage(commit)
* **git commit -a** - commit what you **git add** and what changed since then
* **git commit -m "commit message"** - commit with message
* **git push origin master** - send commits to remote repository
* **git pull** - fetch and merge changes on remote server
* **git checkout -b <branchname>** - create a new branch and switch
 