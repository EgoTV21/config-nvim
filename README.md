# config-nvim

Мой личный конфиг Neovim.

## Установка

1. Скопируй содержимое репозитория в:
   - Windows: `%LOCALAPPDATA%\nvim`
   - Linux/macOS: `~/.config/nvim`
2. Запусти `nvim` — плагины установятся автоматически через `lazy.nvim`.

## Плагины

- **lazy.nvim** — менеджер плагинов
- **telescope.nvim** — поиск файлов и текста
- **telescope-file-browser.nvim** — файловый браузер в Telescope
- **plenary.nvim** — зависимость для Telescope
- **everforest** — тема
- **vim-fugitive** — Git
- **nvim-autopairs** — автозакрытие скобок
- **mini.nvim** — `mini.starter` (стартовый экран) и `mini.comment` (комментарии)
- **nvim-treesitter** — продвинутая подсветка синтаксиса
- **nerdtree** — файловое дерево (боковая панель)

## Сочетания клавиш

| Комбинация | Режим | Действие |
| :--- | :--- | :--- |
| `<leader>y` | N, V | Копировать в системный буфер обмена |
| `<leader>p` | N, V | Вставить из системного буфера обмена |
| `<C-n>` | N | Открыть новое вертикальное окно справа |
| `<Tab>` | N | Переключиться на следующее окно |
| `<S-Tab>` | N | Повернуть окна (rotate windows) |
| `<leader>ff` | N | Открыть файловый браузер Telescope |
| `<leader>o` | N | Поиск файлов (Telescope find_files) |
| `<leader>fs` | N | Поиск текста по проекту (Telescope live_grep) |
| `<leader>e` | N | Переключить NERDTree |
| `gcc` | N | Закомментировать/раскомментировать строку (mini.comment) |
| `gc` + движение | N, V | Закомментировать выделенный блок (mini.comment) |

**Примечание:** `<leader>` — это пробел (`vim.g.mapleader = " "`).
