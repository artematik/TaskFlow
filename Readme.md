# TaskFlow 📋

> Минималистичное приложение для управления задачами на Android

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room-DB-orange?style=for-the-badge)

---

## 📱 О приложении

**TaskFlow** — приложение для ведения списка задач, написанное в рамках учебного проекта по мобильной разработке. Позволяет удобно управлять своими делами: добавлять, редактировать, удалять задачи и отмечать их выполнение.

---

## ✨ Функциональность

- ✅ **Добавление задач** — название и описание через удобный диалог
- ✏️ **Редактирование** — изменение любой задачи в любой момент
- 🗑️ **Удаление** — с подтверждением, чтобы не удалить случайно
- ☑️ **Отметка выполнения** — выполненные задачи визуально отличаются (зачёркнутый курсивный текст, приглушённые цвета)
- 💾 **Сохранение данных** — все задачи сохраняются между сессиями через Room Database
- 🌗 **Тёмная тема** — поддержка системной тёмной темы и Material You (Dynamic Color)

---

## 🛠️ Технологии

| Технология | Назначение |
|---|---|
| **Kotlin** | Основной язык разработки |
| **Jetpack Compose** | Декларативный UI |
| **Room Database** | Локальное хранение данных (SQLite) |
| **ViewModel** | Хранение состояния UI |
| **Kotlin Flow** | Реактивные потоки данных |
| **Material 3** | Дизайн-система |
| **KSP** | Генерация кода для Room |

---

## 🏗️ Архитектура

Проект построен по принципам **MVVM** (Model-View-ViewModel):

```
app/
├── data/
│   ├── Task.kt             # Модель данных (Room Entity)
│   ├── TaskDao.kt          # Интерфейс запросов к БД
│   ├── TaskDatabase.kt     # Singleton база данных
│   └── TaskRepository.kt   # Репозиторий
└── ui/
    ├── TaskViewModel.kt    # Бизнес-логика
    ├── TaskScreen.kt       # Весь UI на Jetpack Compose
    └── theme/              # Цвета, шрифты, тема
```

---

## 🚀 Запуск проекта

1. Клонируй репозиторий:
```bash
git clone https://github.com/ВАШ_НИКНЕЙМ/TaskFlow.git
```

2. Открой проект в **Android Studio**

3. Дождись синхронизации Gradle

4. Запусти на эмуляторе или реальном устройстве (**▶ Run**)

**Требования:** Android 8.0+ (API 26), Android Studio Ladybug или новее

---

## 📸 Скриншоты

<p align="center">
  <img src="screenshots/screen1.png" width="250"/>
  <img src="screenshots/screen2.png" width="250"/>
  <img src="screenshots/screen3.png" width="250"/>
</p>

---

## 👨‍💻 Юрьев Артём Дмитриевич 23КНТ4 

Разработано в рамках курса по мобильной разработке Android.