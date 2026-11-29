# Звіт з лабораторної роботи №6
**Тема:** Інтеграція клієнтської частини з API та обробка помилок  
**Студент:** Биков Олександр  
**Група:** Іпз-22  
**Предметна область:** Інтернет-магазин верхнього одягу «Теплий Сезон»  
**Форма виконання:** Командна (Частина 1 — 50%)  
*(Робилось з Участю ШІ)*
https://ibb.co/20N8bQBV - зробив АPI клієнт
---

## 1. Мета роботи
Навчитись підключати клієнтську частину (frontend) до створеного у лабораторній роботі №5 REST API, виконувати базові операції отримання та відправки даних, розуміти принципи роботи асинхронного JavaScript (`fetch`, `async/await`, Promises), забезпечити надійну обробку HTTP статус-кодів (`200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`), надати користувачу інформативний зворотний зв'язок (індикатори завантаження, сповіщення про помилки та успіх) і створити адаптивний вебінтерфейс.

---

## 2. Особистий внесок у командну роботу (Частина 1 — 50%)

У рамках розподілу завдань у команді з двох осіб мною реалізовано першу половину клієнтської інтеграції (50%), сфокусовану на роботі з базовим та ключовим ресурсом системи — **Каталогом товарів (Products API)**:

1. **Архітектура клієнтської частини (`templates/api_client.html`, `templates/base.html`, `app.py`):**
   - Розроблено повнофункціональну клієнтську вебсторінку з інтеграцією до REST API магазину за адресою `/api-client` (та псевдонімом `/lab06`).
   - Додано навігаційні посилання в основне меню сайту та мобільне меню (`templates/base.html`).
   - Інтерфейс спроєктовано з використанням адаптивного фреймворку Tailwind CSS у фірмовій стилістиці проєкту «Теплий Сезон».

2. **Отримання та відображення списку ресурсів (Fetch GET):**
   - Реалізовано асинхронну функцію `fetchProducts()` на базі `async/await` та `fetch()`.
   - Забезпечено динамічний рендеринг карток товарів у контейнер `products-grid` (назва, категорія у вигляді кольорового бейджа, опис, форматована ціна, ID, кнопка видалення).
   - Реалізовано стан порожнього списку (`empty-state`), якщо за вибраними критеріями нічого не знайдено.
   - Відображається кількість завантажених позицій та замір реального часу відповіді сервера (`⏱️ ms (HTTP 200)`).

3. **Створення нового ресурсу через форму (Fetch POST JSON):**
   - Реалізовано форму додавання товару з полями: назва, категорія, ціна, детальний опис.
   - Відправка даних відбувається асинхронно у суворому форматі JSON (`application/json`) на ендпоінт `POST /api/v1/products` без перезавантаження сторінки (`event.preventDefault()`).
   - Забезпечено блокування кнопки відправки (`disabled`) та анімацію спінера під час очікування відповіді, що унеможливлює подвійні кліки (Double Submit).
   - Після успішного створення (статус `201 Created`) форма автоматично очищується, користувач отримує детальне сповіщення із присвоєним ID, а список товарів оновлюється на льоту.

4. **Комплексна обробка помилок та система сповіщень (Alert System):**
   - Створено модульний компонент сповіщень `showAlert(type, title, messages)` з підтримкою типів `success` (зелений), `error` (червоний) та `warning` (жовтий).
   - **Обробка 400 Bad Request:** коректний парсинг масиву валідаційних помилок `details` з відповіді сервера та виведення їх у вигляді структурованого маркованого списку.
   - **Спеціальна кнопка тестування «🧪 Тест валідації 400»:** заповнює форму невалідними даними (порожня назва, від'ємна ціна), що дозволяє миттєво продемонструвати викладачу реакцію клієнта на помилку бекенду.
   - **Обробка мережевих збоїв:** конструкція `try...catch` перехоплює помилки відсутності зв'язку з сервером (`Failed to fetch`) та виводить зрозумілу інструкцію користувачу.

5. **Розширені можливості (Бонусний функціонал):**
   - **Видалення ресурсів (Fetch DELETE):** асинхронний запит на `DELETE /api/v1/products/<id>` з діалогом підтвердження, анімацією приховування картки та обробкою статусу `204 No Content`.
   - **Фільтрація та пошук:** інтерактивний пошуковий рядок з технікою **debounce (350 мс)** для уникнення зайвого навантаження на сервер, фільтрація за категоріями та кнопка «Скинути».
   - **Підтримка API v1 та API v2:** реалізовано перемикач вкладок між непагінованим API v1 та версією v2 з повноцінними елементами пагінації (сторінка, всього сторінок, кнопки «← Попередня» / «Наступна →»).
   - **Захист від XSS:** весь контент, отриманий з API, проходить санітизацію через функцію `escapeHtml()`.

6. **Матеріали для напарника:**
   - Створено вичерпний посібник `lab-reports/TODO_LAB06_FOR_TEAMMATE.md` (та копію `TODO_LAB06_FOR_TEAMMATE.md` у корені) для виконання другої частини роботи (Замовлення, Промокоди, Трекінг).

---

## 3. Таблиця обробки операцій та статус-кодів (Частина 1)

| Операція | HTTP Метод | URL-адреса | Формат тіла | HTTP Статус | Реакція інтерфейсу |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Отримання каталогу** | `GET` | `/api/v1/products` | — | `200 OK` | Приховується спінер, рендериться сітка карток, оновлюється лічильник кількості |
| **Пагінований каталог** | `GET` | `/api/v2/products?page=1` | — | `200 OK` | Рендериться сторінка, оновлюються номери сторінок та кнопки навігації |
| **Створення товару** | `POST` | `/api/v1/products` | `JSON` | `201 Created` | Зелений алерт з ID товару, скидання форми (`reset()`), перезавантаження списку |
| **Помилка валідації** | `POST` | `/api/v1/products` | `JSON` | `400 Bad Request` | Червоний алерт зі списком помилок із поля `details`, форма зберігає введені дані |
| **Видалення товару** | `DELETE` | `/api/v1/products/<id>` | — | `204 No Content` | Зелений алерт про видалення, візуальне зникнення картки з сітки |
| **Ресурс не знайдено** | `GET` / `DELETE` | `/api/v1/products/9999` | — | `404 Not Found` | Червоний алерт з текстом помилки сервера |
| **Мережевий збій / Офлайн** | Будь-який | — | — | `NetworkError` | Перехоплення у `catch()`, алерт про недоступність сервера |

---

## 4. Архітектура та послідовність взаємодії (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor Користувач
    participant Клієнт as Браузер (api_client.html)
    participant API as Flask REST API (/api/v1)
    participant DB as База даних SQLite

    Note over Користувач, DB: Сценарій 1: Початкове завантаження товарів (GET)
    Користувач->>Клієнт: Відкриває сторінку /api-client
    Клієнт->>Клієнт: showLoading(true) (показ спінера)
    Клієнт->>API: GET /api/v1/products
    API->>DB: SELECT * FROM products ORDER BY created_at DESC
    DB-->>API: Рядки товарів
    API-->>Клієнт: 200 OK [JSON масив товарів]
    Клієнт->>Клієнт: renderProducts(), showLoading(false)

    Note over Користувач, DB: Сценарій 2: Додавання товару з валідацією (POST)
    Користувач->>Клієнт: Заповнює форму та натискає "Додати товар"
    Клієнт->>Клієнт: Блокування кнопки (btnSpinner on)
    Клієнт->>API: POST /api/v1/products {name, category, price, description}
    
    alt Дані валідні (price > 0, name не порожнє)
        API->>DB: INSERT INTO products ...
        DB-->>API: new_id = 21
        API-->>Клієнт: 201 Created {"id": 21, "name": "...", "price": ...}
        Клієнт->>Клієнт: showAlert('success', 'Товар додано ID #21')
        Клієнт->>Клієнт: productForm.reset() + fetchProducts()
    else Помилка валідації (наприклад, price = -100)
        API-->>Клієнт: 400 Bad Request {"error": "...", "details": [...]}
        Клієнт->>Клієнт: showAlert('error', 'Помилка валідації', details)
    end
    Клієнт->>Клієнт: Розблокування кнопки (btnSpinner off)

    Note over Користувач, DB: Сценарій 3: Видалення товару (DELETE)
    Користувач->>Клієнт: Натискає "🗑️ Видалити" на картці
    Клієнт->>API: DELETE /api/v1/products/21
    API->>DB: DELETE FROM products WHERE id = 21
    DB-->>API: 1 рядок змінено
    API-->>Клієнт: 204 No Content
    Клієнт->>Клієнт: showAlert('success', 'Товар видалено') + оновлення DOM
```

---

## 5. Ключові фрагменти реалізованого коду

### 5.1. Асинхронне завантаження даних з API (GET)
```javascript
async function fetchProducts() {
    showLoading(true);
    const startTime = performance.now();

    try {
        let url = '';
        if (state.apiVersion === 'v1') {
            const params = new URLSearchParams();
            if (state.category) params.append('category', state.category);
            if (state.search) params.append('search', state.search);
            url = `/api/v1/products${params.toString() ? '?' + params.toString() : ''}`;
            paginationControls.classList.add('hidden');
        } else {
            const params = new URLSearchParams({ page: state.page, per_page: state.perPage });
            if (state.category) params.append('category', state.category);
            url = `/api/v2/products?${params.toString()}`;
            paginationControls.classList.remove('hidden');
        }

        const response = await fetch(url, {
            method: 'GET',
            headers: { 'Accept': 'application/json' }
        });

        const duration = Math.round(performance.now() - startTime);
        responseTimeEl.textContent = `⏱️ ${duration} ms (HTTP ${response.status})`;

        if (!response.ok) {
            const errData = await response.json().catch(() => ({}));
            throw new Error(errData.error || `Помилка сервера (HTTP ${response.status})`);
        }

        const data = await response.json();
        const items = state.apiVersion === 'v1' ? data : (data.items || []);
        renderProducts(items);

    } catch (error) {
        console.error('Помилка при завантаженні товарів:', error);
        showAlert('error', 'Не вдалося завантажити ресурси з API', error.message);
        productsGrid.innerHTML = '';
        emptyState.classList.remove('hidden');
    } finally {
        showLoading(false);
    }
}
```

### 5.2. Відправка форми через POST з обробкою статус-кодів 201 та 400
```javascript
productForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    setFormSubmitting(true);
    hideAlert();

    const payload = {
        name: document.getElementById('prod-name').value.trim(),
        category: document.getElementById('prod-category').value.trim(),
        price: parseFloat(document.getElementById('prod-price').value),
        description: document.getElementById('prod-desc').value.trim()
    };

    try {
        const response = await fetch('/api/v1/products', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },
            body: JSON.stringify(payload)
        });

        const result = await response.json();

        if (response.status === 201) {
            showAlert('success', 'Товар успішно додано!', 
                      `Створено товар "${result.name}" з ID #${result.id} (HTTP 201 Created).`);
            productForm.reset();
            fetchProducts();
        } else if (response.status === 400) {
            const errorMessages = result.details || [result.error || 'Некоректні дані'];
            showAlert('error', 'Помилка валідації (HTTP 400 Bad Request)', errorMessages);
        } else {
            throw new Error(result.error || `Неочікувана відповідь (HTTP ${response.status})`);
        }

    } catch (error) {
        showAlert('error', 'Помилка виконання запиту', error.message || 'Сервер недоступний');
    } finally {
        setFormSubmitting(false);
    }
});
```

### 5.3. Модуль сповіщень користувача (Alert System)
```javascript
function showAlert(type, title, messages) {
    alertContainer.classList.remove('hidden');
    alertBox.className = 'p-4 rounded-xl flex items-start justify-between shadow-md border ';

    if (type === 'success') {
        alertBox.classList.add('bg-emerald-50', 'text-emerald-900', 'border-emerald-200');
        alertIcon.textContent = '✅';
    } else if (type === 'error') {
        alertBox.classList.add('bg-rose-50', 'text-rose-900', 'border-rose-200');
        alertIcon.textContent = '❌';
    } else {
        alertBox.classList.add('bg-amber-50', 'text-amber-900', 'border-amber-200');
        alertIcon.textContent = '⚠️';
    }

    alertTitle.textContent = title;
    alertMessage.innerHTML = '';

    if (Array.isArray(messages)) {
        const ul = document.createElement('ul');
        ul.className = 'list-disc list-inside space-y-0.5 mt-1';
        messages.forEach(msg => {
            const li = document.createElement('li');
            li.textContent = msg;
            ul.appendChild(li);
        });
        alertMessage.appendChild(ul);
    } else {
        alertMessage.textContent = messages;
    }

    if (type === 'success') {
        setTimeout(() => hideAlert(), 7000);
    }
}
```

---

## 6. Результати тестування

### 6.1. Сценарії перевірки в браузері
1. **Завантаження сторінки (`/api-client`):** Спінер відображається ~20-50 мс, після чого рендериться сітка карток товарів із зазначенням точного часу відповіді сервера.
2. **Додавання валідного товару:** Введення «Зимова парка Nord», категорія «Парки», ціна «4500». Після кліку з'являється зелений банер з кодом 201 Created та ID нового товару, картка миттєво з'являється у списку.
3. **Перевірка обробки 400 Bad Request:** Натискання кнопки «🧪 Тест валідації 400» та відправка форми. З'являється червоне сповіщення з переліком помилок:
   - *Поле "name" обов'язкове і має бути непорожнім рядком.*
   - *Поле "category" обов'язкове і має бути непорожнім рядком.*
   - *Поле "price" має бути додатним числом більше 0.*
4. **Видалення товару:** Натискання «🗑️ Видалити», підтвердження у діалозі — товар плавно зникає, з'являється зелений алерт зі статусом 204 No Content.
5. **Фільтрація та пошук:** Введення тексту в рядок пошуку шукає з паузою 350 мс без перевантаження сторінки.

### 6.2. Автоматичне тестування (`test_api.py`)
Усі маршрути та сторінка клієнта покриті автоматичними тестами:
- Тест `test_13_lab06_client_page` перевіряє код 200, наявність форми `product-form` та виклику `fetchProducts`.
- Результат: **13 з 13 тестів пройдено успішно** (0.224 сек).

---

## 7. Висновки
У ході виконання першої половини лабораторної роботи №6 було успішно реалізовано інтеграцію фронтенду з REST API інтернет-магазину. Використання асинхронного інтерфейсу `fetch` разом із синтаксисом `async/await` забезпечило швидку, плавну та надійну взаємодію без перезавантаження вебсторінки. Створена гнучка система обробки статус-кодів (200, 201, 204, 400, 404, 500) гарантує прозорий зворотний зв'язок для користувача при будь-яких помилках валідації чи серверних збоях. Створено вичерпний посібник для реалізації другої частини роботи напарником.
