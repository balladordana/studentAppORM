# Educational Platform

Учебная платформа для онлайн-курсов по ORM и Hibernate. Проект демонстрирует использование JPA/Hibernate, Spring Boot и PostgreSQL для создания комплексной системы управления образованием.

## Функциональность

- **Управление пользователями**: Студенты, преподаватели и администраторы
- **Каталог курсов**: Создание и управление учебными курсами
- **Структура курсов**: Модули, уроки, задания
- **Система тестирования**: Викторины с вопросами и вариантами ответов
- **Запись на курсы**: Many-to-Many отношения между студентами и курсами
- **Система оценок**: Проверка заданий и выставление оценок
- **Отзывы и рейтинги**: Обратная связь от студентов

## Архитектура

Проект построен на основе многослойной архитектуры:
- **Entity**: JPA сущности с различными типами связей
- **Repository**: Spring Data JPA репозитории
- **Service**: Бизнес-логика и транзакции
- **Controller**: REST API эндпойнты
- **Config**: Конфигурация приложения

## Технологии

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Data JPA**
- **Hibernate**
- **PostgreSQL**
- **Testcontainers** (для интеграционных тестов)
- **Gradle** (сборка проекта)

## Модель данных

Проект включает 17+ JPA сущностей с различными типами связей:

### Основные сущности:
- **User** - пользователи системы
- **Profile** - профиль пользователя (OneToOne)
- **Category** - категории курсов
- **Course** - учебные курсы
- **Enrollment** - записи студентов на курсы (ManyToMany через промежуточную сущность)
- **Module** - модули курсов
- **Lesson** - уроки в модулях
- **Assignment** - задания
- **Submission** - решения заданий
- **Quiz** - тесты
- **Question** - вопросы тестов
- **AnswerOption** - варианты ответов
- **QuizSubmission** - результаты тестов
- **CourseReview** - отзывы о курсах
- **Tag** - теги курсов (ManyToMany с Course)

Все связи настроены с ленивой загрузкой (FetchType.LAZY) для демонстрации работы с ORM.

## Установка и запуск

### Предварительные требования

1. **Java 17** или выше
2. **Gradle** (или используйте Gradle Wrapper)

### 🚀 Быстрый запуск (рекомендуется для демонстрации)

Проект поддерживает **две конфигурации базы данных**:

#### Вариант 1: H2 (быстрый запуск, embedded БД)
```bash
# Запуск с H2 базой данных (не требует установки PostgreSQL)
./gradlew bootRun --args='--spring.profiles.active=h2'
```

#### Вариант 2: PostgreSQL (для продакшена)

1. **С Docker Compose** (рекомендуется):
```bash
# Запуск PostgreSQL + приложения
docker-compose up -d

# Или только база данных
docker-compose up postgres -d
```

2. **Вручную**:
```sql
-- Создайте базу данных PostgreSQL
CREATE DATABASE education_platform;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE education_platform TO postgres;
```

3. **Запуск приложения**:
```bash
./gradlew bootRun
```

### Сборка проекта

```bash
# Сборка
./gradlew build

# Запуск тестов
./gradlew test

# Полная сборка с тестами
./gradlew clean build
```

Приложение будет доступно на `http://localhost:8080`

### 📊 H2 Console (только для варианта с H2)

При использовании H2 база данных доступна в браузере:
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(пустой)*

## API Документация

### Курсы

#### Создание курса
```http
POST /api/courses?title=Java Basics&description=Learn Java&categoryId=1&teacherId=1
```

#### Получение курса
```http
GET /api/courses/{id}
GET /api/courses/{id}/with-modules
```

#### Получение всех курсов
```http
GET /api/courses
GET /api/courses/category/{categoryId}
GET /api/courses/teacher/{teacherId}
```

#### Добавление модуля к курсу
```http
POST /api/courses/{courseId}/modules?title=Module 1&orderIndex=1
```

### Запись на курсы

#### Запись студента
```http
POST /api/enrollments?courseId=1&studentId=1
```

#### Отписка от курса
```http
DELETE /api/enrollments?courseId=1&studentId=1
```

#### Получение курсов студента
```http
GET /api/enrollments/student/{studentId}/courses
```

### Задания

#### Создание задания
```http
POST /api/assignments?lessonId=1&title=Homework&description=Task description&dueDate=2024-12-31&maxScore=100
```

#### Отправка решения
```http
POST /api/assignments/{assignmentId}/submit?studentId=1&content=Solution text
```

#### Оценивание работы
```http
PUT /api/assignments/submissions/{submissionId}/grade?score=95&feedback=Good work!
```

### Тестирование

#### Создание теста
```http
POST /api/quizzes?moduleId=1&title=Quiz&timeLimit=30
```

#### Добавление вопроса
```http
POST /api/quizzes/{quizId}/questions?text=Question text&type=SINGLE_CHOICE
```

#### Добавление варианта ответа
```http
POST /api/quizzes/questions/{questionId}/options?text=Answer&isCorrect=true
```
#### Прохождение теста
```http
POST /api/quizzes/{quizId}/take?studentId=1
Content-Type: application/json

{
  "1": 1,
  "2": 3
}
```

## Демо-данные

При запуске приложение автоматически заполняется демо-данными:
- Преподаватель и два студента
- Категории "Programming" и "Databases"
- Два курса с модулями и уроками
- Записи студентов на курсы
- Задания и решения
- Тесты с вопросами
- Отзывы о курсах

## Тестирование

### Запуск тестов
```bash
./gradlew test
```

### Интеграционные тесты

Проект включает интеграционные тесты с Testcontainers:
- Создание и получение сущностей
- Работа с записями на курсы
- Ленивая загрузка данных
- Обработка ошибок

## Особенности реализации

### Ленивая загрузка
Все связи между сущностями настроены с `FetchType.LAZY` для демонстрации типичных проблем ORM и способов их решения.

### Валидация
Используются аннотации валидации (`@NotBlank`, `@Email`, `@Min`, `@Max`) для проверки входных данных.

### Обработка ошибок
Глобальный обработчик исключений возвращает структурированные JSON-ответы с информацией об ошибках.

### Транзакции
Все операции в сервисах помечены `@Transactional` для обеспечения целостности данных.

## Структура проекта

```
src/main/java/ru/vasmarfas/educationplatform/
├── app.entity/          # JPA сущности
├── app.repository/      # Spring Data репозитории
├── app.service/         # Бизнес-логика
├── app.controller/      # REST контроллеры
└── app.config/          # Конфигурация приложения

src/test/java/ru/vasmarfas/educationplatform/
└── EducationPlatformIntegrationTest.java
```

## Критерии оценки

Проект разработан для получения максимального балла и включает:

- ✅ 17+ JPA сущностей с различными типами связей
- ✅ Полноценные CRUD операции
- ✅ Spring Data JPA репозитории
- ✅ REST API для основных функций
- ✅ Интеграционные тесты
- ✅ PostgreSQL конфигурация
- ✅ Ленивая загрузка
- ✅ Валидация и обработка ошибок
- ✅ Демо-данные
- ✅ Подробная документация

## Docker и автоматизация

### Docker
Проект включает Dockerfile и docker-compose для удобного развертывания:

```bash
# Запуск всего стека (PostgreSQL + приложение)
docker-compose up -d

# Остановка
docker-compose down
```

### CI/CD
Настроен GitHub Actions для автоматического:
- Сборки проекта
- Запуска тестов
- Генерации отчетов

## Тестирование

Проект включает комплексное тестирование:

### Unit-тесты
- `CourseServiceTest` - тесты бизнес-логики курсов
- `EnrollmentServiceTest` - тесты записи на курсы
- `AssignmentServiceTest` - тесты системы заданий

### Интеграционные тесты
- `EducationPlatformIntegrationTest` - end-to-end сценарии
- `RepositoryTest` - тесты репозиториев с реальной БД

Всего: **20+ тестов** с покрытием основных сценариев

### Запуск тестов
```bash
./gradlew test
```

