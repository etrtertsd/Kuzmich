# Создаем файл с таблицей со скриншотами
cat > таблица-команд-со-скриншотами.md << 'EOF'
# 📊 ПОЛНАЯ ТАБЛИЦА 110 КОМАНД GIT СО СКРИНШОТАМИ
| № | Команда | Описание | Основные ключи | Пример | 📸 Скриншот выполнения |
|---|---------|----------|----------------|--------|------------------------|
| 1 | `git init` | Инициализация нового репозитория | `--bare`, `-q` | `git init my-project` |  |
| 2 | `git clone` | Клонирование существующего репозитория | `--depth`, `--branch` | `git clone https://github.com/user/repo.git` |  |
| 3 | `git add` | Добавление файлов в индекс | `.`, `-p`, `-A` | `git add .` |  |
| 4 | `git commit` | Фиксация изменений | `-m`, `-a`, `--amend` | `git commit -m "message"` |  |
| 5 | `git status` | Показать состояние рабочей директории | `-s`, `-b` | `git status` |  |
| 6 | `git push` | Отправка изменений на удаленный репозиторий | `-u`, `--force` | `git push origin main` |  |
| 7 | `git pull` | Загрузка изменений с удаленного репозитория | `--rebase`, `--ff-only` | `git pull origin main` |  |
| 8 | `git fetch` | Загрузка изменений без слияния | `--all`, `--prune` | `git fetch origin` |  |
| 9 | `git branch` | Работа с ветками | `-a`, `-d`, `-v` | `git branch feature/new` |  |
| 10 | `git checkout` | Переключение между ветками | `-b`, `-f` | `git checkout -b feature` |  |
| 11 | `git merge` | Слияние веток | `--no-ff`, `--squash` | `git merge feature` |  |
| 12 | `git diff` | Показать изменения | `--staged`, `HEAD~1` | `git diff HEAD~1` |  |
| 13 | `git log` | История коммитов | `--oneline`, `--graph` | `git log --oneline` |  |
| 14 | `git reset` | Сброс изменений | `--soft`, `--hard` | `git reset --soft HEAD~1` |  |
| 15 | `git revert` | Отмена коммита | `-n`, `--no-edit` | `git revert abc123` |  |
| 16 | `git stash` | Временное сохранение изменений | `save`, `pop`, `list` | `git stash save "work"` |  |
| 17 | `git tag` | Работа с тегами | `-a`, `-s`, `-l` | `git tag -a v1.0` |  |
| 18 | `git remote` | Управление удаленными репозиториями | `add`, `-v`, `remove` | `git remote add origin url` |  |
| 19 | `git show` | Показать информацию о коммите | `--stat`, `--name-only` | `git show HEAD` |  |
| 20 | `git rm` | Удаление файлов | `--cached`, `-r` | `git rm file.txt` |  |
| 21 | `git mv` | Перемещение файлов | (нет) | `git mv old.txt new.txt` |  |
| 22 | `git clean` | Очистка неотслеживаемых файлов | `-f`, `-d`, `-n` | `git clean -fd` |  |
| 23 | `git grep` | Поиск текста в файлах репозитория | `-n`, `-i` | `git grep "TODO"` |  |
| 24 | `git rebase` | Перебазирование ветки | `-i`, `--continue` | `git rebase -i HEAD~3` |  |
| 25 | `git cherry-pick` | Применение конкретного коммита | `-n`, `-x` | `git cherry-pick abc123` |  |
| 26 | `git bisect` | Бинарный поиск бага | `start`, `bad`, `good` | `git bisect start` |  |
| 27 | `git blame` | Авторство строк файла | `-L`, `-w` | `git blame file.txt` |  |
| 28 | `git config` | Настройка параметров Git | `--global`, `--list` | `git config user.name` |  |
| 29 | `git help` | Помощь по командам | (команда) | `git help commit` |  |
| 30 | `git archive` | Создание архива | `--format=zip` | `git archive -o repo.zip HEAD` |  |
| 31 | `git describe` | Описать коммит | `--tags`, `--always` | `git describe --tags` |  |
| 32 | `git shortlog` | Сводка по авторам | `-sn`, `-e` | `git shortlog -sn` |  |
| 33 | `git whatchanged` | Что изменилось | `-p`, `--since` | `git whatchanged --since="1 week"` |  |
| 34 | `git reflog` | История ссылок | `show`, `expire` | `git reflog show` |  |
| 35 | `git gc` | Сборка мусора | `--auto`, `--aggressive` | `git gc --auto` |  |
| 36 | `git fsck` | Проверка целостности | `--full`, `--unreachable` | `git fsck --full` |  |
| 37 | `git prune` | Удаление мусора | `--expire`, `--verbose` | `git prune --expire=now` |  |
| 38 | `git count-objects` | Подсчет объектов | `-v`, `-H` | `git count-objects -vH` |  |
| 39 | `git verify-pack` | Проверка pack файлов | `-v` | `git verify-pack -v .git/objects/pack/*.idx` |  |
| 40 | `git cat-file` | Информация об объектах | `-t`, `-p` | `git cat-file -t HEAD` |  |
| 41 | `git update-index` | Обновление индекса | `--assume-unchanged` | `git update-index --assume-unchanged file` |  |
| 42 | `git write-tree` | Запись дерева объектов | (нет) | `git write-tree` |  |
| 43 | `git commit-tree` | Коммит из дерева | `-p`, `-m` | `git commit-tree abc -m "msg"` |  |
| 44 | `git mktree` | Создание дерева | `-z` | `echo "100644 blob abc file" | git mktree` |  |
| 45 | `git mktag` | Создание тега | `--strict` | `git mktag < tag-file` |  |
| 46 | `git unpack-file` | Распаковка файла | (нет) | `git unpack-file abc123` |  |
| 47 | `git diff-index` | Сравнение с индексом | `--cached` | `git diff-index HEAD` |  |
| 48 | `git update-ref` | Обновление ссылок | `-d` | `git update-ref refs/heads/new abc123` |  |
| 49 | `git symbolic-ref` | Символические ссылки | `-q` | `git symbolic-ref HEAD` |  |
| 50 | `git check-ignore` | Проверка .gitignore | `-v` | `git check-ignore -v file` |  |
| 51 | `git check-mailmap` | Проверка mailmap | `--stdin` | `echo "Name" | git check-mailmap` |  |
| 52 | `git check-ref-format` | Проверка имени ссылки | `--branch` | `git check-ref-format --branch "name"` |  |
| 53 | `git column` | Форматирование в колонки | `--mode=column` | `git branch  git column --mode=column` |  |
| 54 | `git credential-cache` | Кэш учетных данных | `--timeout` | `git credential-cache --timeout=3600` |  |
| 55 | `git credential-store` | Хранилище учетных данных | `--file` | `git credential-store --file=~/.git-credentials` |  |
| 56 | `git fmt-merge-msg` | Формат сообщения слияния | `--log` | `git fmt-merge-msg < .git/MERGE_MSG` |  |
| 57 | `git interpret-trailers` | Управление трейлерами | `--trailer` | `git interpret-trailers --trailer="Signed-by: Name"` |  |
| 58 | `git mailinfo` | Информация из email | `-k` | `git mailinfo msg diff` |  |
| 59 | `git mailsplit` | Разделение mbox | `-o` | `git mailsplit -o patches < mailbox` |  |
| 60 | `git merge-file` | Слияние трех файлов | `-p` | `git merge-file current base other` |  |
| 61 | `git merge-index` | Слияние по индексу | `-o` | `git merge-index -o git-merge-one-file` |  |
| 62 | `git merge-one-file` | Слияние одного файла | (нет) | `git merge-one-file base current other` |  |
| 63 | `git patch-id` | ID патча | `--stable` | `git patch-id < patch.diff` |  |
| 64 | `git rerere` | Повторное разрешение конфликтов | `clear`, `diff` | `git rerere diff` |  |
| 65 | `git rev-list` | Список коммитов | `--all`, `--since` | `git rev-list --all --since="2024-01-01"` |  |
| 66 | `git rev-parse` | Разбор параметров | `--git-dir`, `--show-toplevel` | `git rev-parse --show-toplevel` |  |
| 67 | `git stripspace` | Удаление пробелов | `-s` | `echo "  text  " | git stripspace` |  |
| 68 | `git var` | Показать переменные | `-l` | `git var GIT_AUTHOR_IDENT` |  |
| 69 | `git web--browse` | Открыть в браузере | `-b` | `git web--browse https://github.com` |  |
| 70 | `git apply` | Применить патч | `--stat` | `git apply patch.diff` |  |
| 71 | `git checkout-index` | Копирование из индекса | `-a` | `git checkout-index -a` |  |
| 72 | `git commit-graph` | Граф коммитов | `write` | `git commit-graph write --reachable` |  |
| 73 | `git get-tar-commit-id` | ID из tar архива | (нет) | `git get-tar-commit-id < archive.tar` |  |
| 74 | `git gui` | Графический интерфейс | `--version` | `git gui` |  |
| 75 | `git merge-base` | Общий предок | `--all` | `git merge-base main feature` |  |
| 76 | `git name-rev` | Символическое имя | `--tags` | `git name-rev HEAD` |  |
| 77 | `git pack-redundant` | Избыточные pack файлы | `--all` | `git pack-redundant --all` |  |
| 78 | `git range-diff` | Сравнение диапазонов | `--creation-factor` | `git range-diff main..f1 main..f2` |  |
| 79 | `git read-tree` | Чтение дерева в индекс | `-m` | `git read-tree -m HEAD feature` |  |
| 80 | `git sh-i18n` | Интернационализация | `--env` | `git sh-i18n --env` |  |
| 81 | `git show-branch` | Показать ветки | `--all` | `git show-branch --all` |  |
| 82 | `git show-index` | Показать индекс pack | `--object-format` | `git show-index < .git/objects/pack/pack-*.idx` |  |
| 83 | `git show-ref` | Показать ссылки | `--heads` | `git show-ref --heads` |  |
| 84 | `git stage` | Синоним для git add | `.`, `-p` | `git stage .` |  |
| 85 | `git unpack-objects` | Распаковка объектов | `-n` | `git unpack-objects < pack-file.pack` |  |
| 86 | `git update-server-info` | Обновить серверную информацию | `-f` | `git update-server-info` |  |
| 87 | `git upload-archive` | Сервер для archive | `--verbose` | `git upload-archive .` |  |
| 88 | `git upload-pack` | Сервер для fetch | `--stateless-rpc` | `git upload-pack .` |  |
| 89 | `git cvsexportcommit` | Экспорт в CVS | `-c`, `-p` | `git cvsexportcommit -c -p -v HEAD` |  |
| 90 | `git cvsimport` | Импорт из CVS | `-A` | `git cvsimport -C repo -d :pserver:user@server:/path` |  |
| 91 | `git imap-send` | Отправка по IMAP | `--curl` | `git imap-send --folder=INBOX.Drafts` |  |
| 92 | `git quiltimport` | Импорт quilt | `--patches` | `git quiltimport --patches=patches/*` |  |
| 93 | `git request-pull` | Запрос на pull | `-p` | `git request-pull origin/main feature` |  |
| 94 | `git send-email` | Отправка email | `--to` | `git send-email --to=dev@list.org patch.patch` |  |
| 95 | `git svn` | Работа с SVN | `clone`, `dcommit` | `git svn clone https://svn.example.com/project` |  |
| 96 | `git filter-branch` | Переписать историю | `--tree-filter` | `git filter-branch --tree-filter 'rm -f pass.txt' HEAD` |  |
| 97 | `git replace` | Замена объектов | `--edit` | `git replace bad good` |  |
| 98 | `git credential` | Учетные данные | `fill` | `git credential fill` |  |
| 99 | `git verify-commit` | Проверка подписи коммита | `--verbose` | `git verify-commit HEAD` |  |
| 100 | `git verify-tag` | Проверка подписи тега | `--verbose` | `git verify-tag v1.0` |  |
| 101 | `git worktree` | Несколько рабочих деревьев | `add` | `git worktree add ../hotfix hotfix` |  |
| 102 | `git notes` | Заметки к коммитам | `add` | `git notes add -m "заметка" abc123` |  |
| 103 | `git bundle` | Упаковка в bundle | `create` | `git bundle create repo.bundle HEAD main` |  |
| 104 | `git daemon` | Git демон | `--export-all` | `git daemon --export-all --base-path=/git` |  |
| 105 | `git instaweb` | Веб-интерфейс | `--httpd` | `git instaweb --httpd=webrick --start` |  |
| 106 | `git mergetool` | Инструмент слияния | `--tool` | `git mergetool --tool=vimdiff` |  |
| 107 | `git difftool` | Инструмент сравнения | `--tool` | `git difftool --tool=meld HEAD~1` |  |
| 108 | `git submodule` | Подмодули | `add`, `update` | `git submodule add https://github.com/user/sub.git` |  |
| 109 | `git switch` | Переключение веток (новая) | `-c` | `git switch -c new-branch` |  |
| 110 | `git restore` | Восстановление файлов (новая) | `--staged` | `git restore --staged file.txt` |  |
|111| `git config` | назначить пользователя |  `user.name`, `user.email`| `git config user.name "SashaMIX11"` |  |
## 📁 **КАК ДОБАВЛЯТЬ СКРИНШОТЫ:**

### **Метод 1: Через Issues GitHub**
1. Создайте Issue с названием `[Скриншот] Команда #`
2. Перетащите файл скриншота в поле описания
3. Укажите номер команды и ваше имя
4. Закройте Issue после проверки

### **Метод 2: Через Pull Request**
1. Создайте папку `screenshots/[номер-команды]/`
2. Положите туда скриншот с именем `ваш-username.png`
3. Создайте PR с описанием выполненной команды
4. Скриншот автоматически добавится в таблицу

### **Метод 3: Через Discussions**
1. Откройте Discussions в репозитории
2. Создайте пост с категорией "Скриншоты"
3. Прикрепите скриншот и опишите выполнение
4. Отметьте команду как выполненную

## 🖼️ **ТРЕБОВАНИЯ К СКРИНШОТАМ:**

1. **Формат:** PNG или JPG
2. **Размер:** не более 2MB
3. **Содержание:** виден терминал VSCode с командой
4. **Имя файла:** `команда-номер-username-дата.png`
5. **Видимость:** результат выполнения команды должен быть читаем

## 🔗 **ССЫЛКИ НА СКРИНШОТЫ В ТАБЛИЦЕ:**

Каждая ячейка "📸 Скриншот выполнения" содержит Markdown-ссылку вида: https://screenshots/01-git-init.png

**Чтобы добавить свой скриншот:**
1. Скопируйте путь: `screenshots/01-git-init.png`
2. Загрузите свой скриншот в папку `screenshots/`
3. Или замените ссылку на ссылку к вашему скриншоту на GitHub

## 📊 АВТОМАТИЧЕСКАЯ ГЕНЕРАЦИЯ ТАБЛИЦЫ:
```bash
# Скрипт для обновления таблицы со скриншотами
cat > update-table-with-screenshots.sh << 'EOF'
#!/bin/bash
# Скрипт обновления таблицы команд со скриншотами

TABLE_FILE="таблица-команд-со-скриншотами.md"
SCREENSHOTS_DIR="screenshots"

echo "# 📊 ПОЛНАЯ ТАБЛИЦА 110 КОМАНД GIT СО СКРИНШОТАМИ" > $TABLE_FILE
echo "" >> $TABLE_FILE
echo "| № | Команда | Описание | Основные ключи | Пример | 📸 Скриншот выполнения |" >> $TABLE_FILE
echo "|---|---------|----------|----------------|--------|------------------------|" >> $TABLE_FILE

# Команды 1-30 (базовые)
commands=(
    "1|git init|Инициализация нового репозитория|--bare, -q|git init my-project|"
    "2|git clone|Клонирование существующего репозитория|--depth, --branch|git clone https://github.com/user/repo.git|"
    "3|git add|Добавление файлов в индекс|., -p, -A|git add .|"
    # ... добавьте остальные 110 команд
)

for cmd in "${commands[@]}"; do
    IFS='|' read -r num name desc keys example <<< "$cmd"
    
    # Проверяем есть ли скриншот
    screenshot_path=""
    if [ -f "$SCREENSHOTS_DIR/$num-$name.png" ]; then
        screenshot_path="![$name]($SCREENSHOTS_DIR/$num-$name.png)"
    elif [ -f "$SCREENSHOTS_DIR/$(printf "%03d" $num).png" ]; then
        screenshot_path="![$name]($SCREENSHOTS_DIR/$(printf "%03d" $num).png)"
    else
        screenshot_path="*Скриншот отсутствует*"
    fi
    
    echo "| $num | \`$name\` | $desc | $keys | \`$example\` | $screenshot_path |" >> $TABLE_FILE
done

echo "" >> $TABLE_FILE
echo "## 📸 СТАТИСТИКА СКРИНШОТОВ" >> $TABLE_FILE
echo "" >> $TABLE_FILE

# Считаем скриншоты
total_screenshots=$(find $SCREENSHOTS_DIR -name "*.png" -o -name "*.jpg" | wc -l)
echo "- Всего скриншотов: $total_screenshots/110" >> $TABLE_FILE
echo "- Процент выполнения: $((total_screenshots * 100 / 110))%" >> $TABLE_FILE

echo "✅ Таблица обновлена!" 
EOF

chmod +x update-table-with-screenshots.sh