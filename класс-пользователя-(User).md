# Класс: User

---

## Описание

Класс User представляет собой модель пользователя системы. Он содержит информацию о пользователе, его эссе и записях.

---

## Поля

1. **Email (string)**
   - *Описание:* Email пользователя.

2. **Password (string)**
   - *Описание:* Пароль пользователя.

3. **Entries (Dictionary<DateTime, List<string>>)**
   - *Описание:* Словарь, содержащий записи пользователя по датам.

4. **Essays (List<string>)**
   - *Описание:* Список эссе пользователя.

---

## Методы

1. **GetData(string email)**
   - *Описание:* Получает данные пользователя по его email, включая эссе и записи.

2. **GetEssaysByUserId(int userId) -> List<string>**
   - *Описание:* Получает список эссе пользователя по его ID.

3. **GetEntriesByUserId(int userId) -> Dictionary<DateTime, List<string>>**
   - *Описание:* Получает записи пользователя по его ID.

4. **AddEntry(DateTime date, string entry)**
   - *Описание:* Добавляет запись пользователя по указанной дате.

5. **RemoveEntry(DateTime date, string entryToRemove)**
   - *Описание:* Удаляет запись пользователя по указанной дате.

6. **EditEntry(DateTime date, string oldEntry, string newEntry)**
   - *Описание:* Редактирует запись пользователя по указанной дате.

7. **AddEssay(string essay)**
   - *Описание:* Добавляет эссе пользователя.

8. **RemoveEssay(string essayToRemove)**
   - *Описание:* Удаляет эссе пользователя.

9. **EditEssay(string oldEssay, string newEssay)**
   - *Описание:* Редактирует эссе пользователя.

10. **IsUserExistAsync(string email, string password) -> Task<bool>**
    - *Описание:* Проверяет существование пользователя по email и паролю.

11. **IsEmailExistsAsync(string email, string password) -> Task<bool>**
    - *Описание:* Проверяет существование email в базе данных.

12. **IsEmailExistsInDatabaseAsync(string email) -> Task<bool>**
    - *Описание:* Проверяет существование email в базе данных.

13. **CreateUserAsync(string email, string password) -> Task**
    - *Описание:* Создает нового пользователя.

14. **UpdatePasswordInDatabaseAsync(string email, string newPassword) -> Task<bool>**
    - *Описание:* Обновляет пароль пользователя в базе данных.

---
