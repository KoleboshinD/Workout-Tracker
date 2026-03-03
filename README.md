<div align="center">
<h1>Workout</h1>
<h3><em>Современная платформа для фитнес-коучинга с обширной базой данных упражнений</em></h3>
</div>

## Содержание

- [О проекте](#about)
- [Быстрый старт](#quick-start)
- [Импорт базы данных упражнений](#exercise-database-import)
- [Архитектура проекта](#project-architecture)
- [Участие в проекте](#contributing)
- [Самостоятельное размещение](#deployment--self-hosting)
- [Ресурсы](#resources)

## Участники

- #### Барышева Лидия
- #### Партиков Ростислав
- #### Колебошин Данила

## О проекте

Комплексная платформа для фитнес-тренировок, позволяющая создавать планы тренировок, отслеживать прогресс и получать доступ к обширной базе данных упражнений с
подробными инструкциями и видеодемонстрациями.

## Быстрый старт

### Необходимые компоненты

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/) (v8+)
- [Docker](https://www.docker.com/)

### Установка

1. **Клонируйте репозиторий**

```bash

git clone https://github.com/KoleboshinD/Workout-Tracker.git
cd workout

```

2. **Выберите способ установки:**

<подробности>
<краткое описание><b>🐳 С помощью Docker</b></краткое описание>

### Установка Docker

1. **Скопируйте переменные окружения**

```bash

cp .env.example .env
```

2. **Запуск всего необходимого для разработки:**

```sh
make dev
```

- Это запустит базу данных в Docker, выполнит миграции, заполнит базу данных и запустит сервер разработки Next.js.

- Чтобы остановить службы, выполните команду `make down`

3. **Откройте браузер** Перейдите по адресу [http://localhost:3000](http://localhost:3000)

</details>

<details>
<summary><b>💻 Без Docker</b></summary>

### Ручная установка

1. **Установите зависимости**

```bash
pnpm install
```

2. **Скопируйте переменные окружения**

```bash
cp .env.example .env
```

3. **Настройте базу данных PostgreSQL**

- Если у вас ее еще нет, установите PostgreSQL локально

- Создайте базу данных с именем `workout_Tracker`: `createdb -h localhost -p 5432 -U postgres Workout_Tracker`

4. **Выполните миграции базы данных**

```bash
npx prisma migrate dev
```

5. **Заполнение базы данных (необязательно)**

См. раздел - [Импорт базы данных упражнений](#exercise-database-import)

6. **Запуск сервера разработки**

```bash
pnpm dev
```

7. **Откройте браузер** Перейдите по адресу [http://localhost:3000](http://localhost:3000)

</details>

## Импорт базы данных упражнений 

Проект включает в себя комплексную базу данных упражнений. Для импорта примеров упражнений:

### Предварительные условия для импорта

1. **Подготовьте CSV-файл**

Ваш CSV-файл должен содержать следующие столбцы:

```
id,name,name_en,description,description_en,full_video_url,full_video_image_url,introduction,introduction_en,slug,slug_en,attribute_name,attribute_value
```

Вы можете использовать предоставленный пример.

### Команды импорта

```bash
# Импорт упражнений из CSV-файла
pnpm run import:exercises-full /path/to/your/exercises.csv

# Пример с предоставленными данными
pnpm run import:exercises-full ./data/sample-exercises.csv
```

### Пример формата CSV

```csv
id,name,name_en,description,description_en,full_video_url,full_video_image_url,introduction,introduction_en,slug,slug_en,attribute_name,attribute_value
157,"Fentes arrières à la barre","Barbell Reverse Lunges","<p>Stand upright...</p>","<p>Stand вертикальное положение...</p>",https://youtube.com/...,https://img.youtube.com/...,slug-fr,slug-en,TYPE,STRENGTH
157,"Обратные выпады со штангой","Обратные выпады со штангой","<p>Встаньте прямо...</p>","<p>Встаньте прямо...</p>",https://youtube.com/...,https://img.youtube.com/...,slug-fr,slug-en,PRIMARY_MUSCLE,QUADRICEPS
```

Хотите неограниченные упражнения для местного развития?

Просто отправьте запрос в chatGPT, используя подсказку из `./scripts/import-exercises-with-attributes.prompt.md`

## Архитектура проекта

Этот проект следует принципам **Feature-Sliced ​​Design (FSD)** с использованием маршрутизатора приложений Next.js:

```
src/
├── app/ # Страницы, маршруты и макеты Next.js
├── processes/ # Бизнес-процессы (многофункциональные)
├── widgets/ # Компонуемый пользовательский интерфейс с логикой (боковая панель, заголовок)
├── features/ # Бизнес-единицы (аутентификация, управление упражнениями)
├── entities/ # Доменные сущности (пользователь, упражнение, тренировка)
├── shared/ # Общий код (UI, lib, config, types)
└── styles/ # Глобальные CSS, темы
```

### Принципы архитектуры

- **Функционально-ориентированный**: каждая функция независима и может быть использована повторно
- **Четкая изоляция предметной области**: `shared` → `entities` → `features` → `widgets` → `app`
- **Согласованность**: между бизнес-логикой, пользовательским интерфейсом и слоями данных

### Пример структуры функций

```
features/
└── exercise-management/
├── ui/ # Компоненты пользовательского интерфейса (ExerciseForm, ExerciseCard)
├── model/ # Хуки, управление состоянием (useExercises)
├── lib/ # Утилиты (exercise-helpers)
└── api/ # Действия сервера или вызовы API
```

### Рабочий процесс разработки

1. **Создайте задачу** для функции/ошибки, над которой вы хотите работать. 1. Скажите, что вы будете над этим работать (или нет).
2. Создайте форк репозитория.
3. Создайте свою ветку feature|fix|chore|refactor (`git checkout -b feature/amazing-feature`).
4. Внесите изменения в соответствии с нашими [стандартами кода](#code-style).
5. Зафиксируйте изменения (`git commit -m 'feat: add amazing feature'`).
6. Отправьте изменения в ветку (`git push origin feature/amazing-feature`).
7. Откройте Pull Request (одна задача = один PR).

**📋 Полные рекомендации по участию см. в нашем [Руководстве по участию](CONTRIBUTING.md)**

### Стиль кода

- Следуйте лучшим практикам TypeScript.
- Используйте архитектуру Feature-Sliced ​​Design.
- Пишите содержательные сообщения коммитов.

## Развертывание / Самостоятельное размещение

> 📖 **Подробные инструкции по самостоятельному размещению см. в нашем [Полном самостоятельном размещении]. Руководство по размещению Workout.Tracker (docs/SELF-HOSTING.md)**
>
> 📺 **Вы также можете посмотреть [3-минутное видеоруководство по самостоятельному размещению Workout-Tracker](https://www.youtube.com/watch?v=HQecjb0CfAo).**

Чтобы заполнить базу данных примерами упражнений, установите переменную окружения `SEED_SAMPLE_DATA` в значение `true`.

### Использование Docker

```bash
# Создание образа Docker
docker build -t yourusername/workout-Tracker .

# Запуск контейнера
docker run -p 3000:3000 --env-file .env.production yourusername/Workout-Tracker
```

### Использование Docker Compose

#### DATABASE_URL

Обновите `host`, чтобы он указывал на службу `postgres` вместо `localhost`
`DATABASE_URL=postgresql://username:password@postgres:5432/Workout_Tracker`

```bash
docker compose up -d
```

### Ручное развертывание

```bash
# Сборка приложения
pnpm build

# Выполнение миграций базы данных
export DATABASE_URL="your-production-db-url"
npx prisma migrate deploy

# Запуск производственного сервера
pnpm start
```

## Ресурсы

- [Feature-Sliced Дизайн](https://feature-sliced.design/)
- [Документация Next.js](https://nextjs.org/docs)
- [Документация Prisma](https://www.prisma.io/docs/)
- [Улучшенная аутентификация](https://github.com/better-auth/better-auth)
