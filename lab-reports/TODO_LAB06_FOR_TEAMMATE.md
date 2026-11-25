# 📋 Інструкція для напарника: Реалізація Частини 2 (50%) — Лабораторна робота №6

Привіт! Першу половину лабораторної роботи №6 (50%) вже **повністю виконано та протестовано**:
1. **Інфраструктура клієнта:**
   - Створено сторінку клієнтської частини на базі Tailwind CSS за адресою `http://127.0.0.1:5000/api-client` (або `http://127.0.0.1:5000/lab06`).
   - Додано навігаційні кнопки в шапку сайту (`templates/base.html`).
2. **Базовий ресурс (Товари — Products API):**
   - Реалізовано асинхронне отримання списку товарів через `fetch()` та `async/await` (`GET /api/v1/products` та `GET /api/v2/products`).
   - Динамічний рендеринг карток товарів у DOM, бейджі категорій, ціни, фільтрація, живий пошук з debounce.
   - Форма додавання нового товару через `POST /api/v1/products` з відправкою JSON.
   - Повне видалення товарів через `DELETE /api/v1/products/<id>` з кодом `204 No Content`.
3. **Обробка помилок та UI зворотний зв'язок:**
   - Компонент сповіщень `showAlert()` для статусів `201 Created`, `204 No Content`, `400 Bad Request` (парсинг `details`), `404 Not Found`, `500 Server Error` та мережевих помилок (`Failed to fetch`).
   - Індикатор завантаження (спінер) та захист від подвійного натискання кнопок.
   - Кнопка швидкого тестування валідації (`btnFillInvalid`) для демонстрації викладачу.

---

## 🎯 Твоє завдання на 50% (Частина 2):

Тобі необхідно інтегрувати клієнтську частину з **бізнес-логікою Замовлень (Orders)** та **Промокодів (Coupons)**, які ти проєктував у другій половині ЛР5:

1. **Форма оформлення замовлення (Fast Checkout Widget):**
   - Поля: ПІБ покупця, телефон, адреса доставки, вибір товару з каталогу або фіксований тестовий кошик, поле введення промокоду.
   - Відправка асинхронного `POST /api/v1/orders` у форматі JSON.
   - Обробка статусу `201 Created` (виведення номеру створеного замовлення) та `400 Bad Request` (помилки валідації телефону/адреси).
2. **Асинхронна валідація промокоду (Live Coupon Validation):**
   - Кнопка або подія введення промокоду з відправкою `POST /api/v1/coupons/validate`.
   - Динамічний перерахунок підсумкової суми зі знижкою та виведення зеленого бейджа з відсотком знижки (або червоного тексту помилки, якщо промокод не існує чи прострочений).
3. **Трекінг / Перевірка статусу замовлення за ID:**
   - Поле введення номера замовлення (ID) та кнопка «Перевірити статус».
   - Асинхронний запит `GET /api/v1/orders/<id>`.
   - Відображення деталей: поточний статус (наприклад, «В обробці», «Відправлено»), дата оформлення, перелік замовлених товарів та підсумкова сума. Обробка `404 Not Found`.

---

## 🛠️ Покрокова інструкція реалізації

### Крок 1. Оновити розмітку в `templates/api_client.html`

Знайди блок з ідентифікатором `<div id="teammate-section">...</div>` (знаходиться внизу шаблону `templates/api_client.html`) та заміни його на повноцінний функціональний блок для замовлень:

```html
<!-- СЕКЦІЯ ЧАСТИНИ 2: ЗАМОВЛЕННЯ ТА ПРОМОКОДИ -->
<div id="teammate-section" class="mt-12 bg-white rounded-2xl shadow-sm border border-gray-200 p-6 sm:p-8">
    <div class="border-b border-gray-100 pb-4 mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
        <div>
            <span class="inline-block bg-indigo-100 text-indigo-800 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider mb-1">
                Частина 2 (Виконано напарником)
            </span>
            <h3 class="text-xl font-bold text-gray-800">
                🛒 Оформлення замовлення та перевірка промокодів
            </h3>
            <p class="text-xs text-gray-500 mt-1">
                Асинхронна робота з ресурсами <code class="text-blue-600 bg-gray-100 px-1 py-0.5 rounded">POST /api/v1/orders</code>, 
                <code class="text-blue-600 bg-gray-100 px-1 py-0.5 rounded">POST /api/v1/coupons/validate</code> та 
                <code class="text-blue-600 bg-gray-100 px-1 py-0.5 rounded">GET /api/v1/orders/{id}</code>
            </p>
        </div>
        <span class="px-3 py-1 text-xs font-bold rounded-full bg-emerald-100 text-emerald-800 self-start sm:self-auto">
            Live Orders API
        </span>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        
        <!-- ЛІВА ЧАСТИНА: ФОРМА ШВИДКОГО ОФОРМЛЕННЯ ЗАМОВЛЕННЯ -->
        <div class="lg:col-span-7">
            <h4 class="font-bold text-gray-800 text-sm mb-3 flex items-center gap-2">
                <span>📝</span> Форма замовлення (Fast Checkout)
            </h4>

            <form id="order-form" class="space-y-4 bg-gray-50 p-5 rounded-2xl border border-gray-200">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="order-name" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                            ПІБ Одержувача <span class="text-red-500">*</span>
                        </label>
                        <input type="text" id="order-name" required placeholder="Олександр Петренко"
                               class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                    </div>
                    <div>
                        <label for="order-phone" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                            Номер телефону <span class="text-red-500">*</span>
                        </label>
                        <input type="tel" id="order-phone" required placeholder="+380671234567"
                               class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                    </div>
                </div>

                <div>
                    <label for="order-address" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                        Адреса доставки (Нова Пошта / кур'єр) <span class="text-red-500">*</span>
                    </label>
                    <input type="text" id="order-address" required placeholder="м. Київ, відділення №15"
                           class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                </div>

                <!-- Вибір товару для замовлення -->
                <div>
                    <label for="order-product-select" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                        Товар для придбання <span class="text-red-500">*</span>
                    </label>
                    <div class="flex gap-2">
                        <select id="order-product-select" class="flex-grow px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                            <option value="1" data-price="3200">Зимова куртка-пуховик (3200 ₴)</option>
                            <option value="2" data-price="4500">Пальто вовняне Classic (4500 ₴)</option>
                            <option value="3" data-price="2800">Парка осіння Casual (2800 ₴)</option>
                        </select>
                        <input type="number" id="order-quantity" value="1" min="1" max="10" class="w-20 px-3 py-2 text-sm border border-gray-300 rounded-xl text-center bg-white">
                    </div>
                </div>

                <!-- Блок промокоду -->
                <div class="pt-2 border-t border-gray-200">
                    <label for="order-coupon" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                        Промокод на знижку
                    </label>
                    <div class="flex gap-2">
                        <input type="text" id="order-coupon" placeholder="наприклад, SALE10"
                               class="flex-grow px-3.5 py-2 text-sm border border-gray-300 rounded-xl uppercase font-mono tracking-wider focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                        <button type="button" id="btn-validate-coupon"
                                class="bg-gray-800 hover:bg-black text-white px-4 py-2 rounded-xl text-xs font-bold transition">
                            Застосувати
                        </button>
                    </div>
                    <div id="coupon-status" class="text-xs mt-1.5 hidden"></div>
                </div>

                <!-- Підсумок до оплати -->
                <div class="p-3 bg-indigo-50/70 border border-indigo-100 rounded-xl flex items-center justify-between">
                    <div>
                        <span class="text-xs text-indigo-700 block">Сума до сплати:</span>
                        <div class="flex items-baseline gap-2">
                            <span id="order-total-price" class="text-xl font-black text-indigo-950">3200.00 ₴</span>
                            <span id="order-discount-badge" class="text-xs font-bold text-emerald-600 hidden"></span>
                        </div>
                    </div>
                    <button type="submit" id="btn-submit-order"
                            class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold px-6 py-2.5 rounded-xl text-sm transition shadow-md">
                        Підтвердити замовлення
                    </button>
                </div>
            </form>
        </div>

        <!-- ПРАВА ЧАСТИНА: ТРЕКІНГ ЗАМОВЛЕННЯ ЗА ID -->
        <div class="lg:col-span-5 space-y-4">
            <h4 class="font-bold text-gray-800 text-sm mb-3 flex items-center gap-2">
                <span>🔍</span> Перевірка статусу замовлення (Tracking)
            </h4>

            <div class="bg-gray-50 p-5 rounded-2xl border border-gray-200">
                <label for="track-order-id" class="block text-xs font-bold text-gray-600 uppercase mb-1">
                    Введіть номер замовлення (#ID)
                </label>
                <div class="flex gap-2 mb-4">
                    <input type="number" id="track-order-id" placeholder="наприклад, 1"
                           class="flex-grow px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:ring-2 focus:ring-indigo-500 outline-none bg-white">
                    <button type="button" id="btn-track-order"
                            class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-xl text-xs font-bold transition">
                        Знайти
                    </button>
                </div>

                <!-- Результат пошуку замовлення -->
                <div id="track-result" class="hidden bg-white p-4 rounded-xl border border-gray-200 shadow-xs space-y-2">
                    <div class="flex items-center justify-between border-b pb-2">
                        <span class="font-bold text-sm text-gray-800" id="track-result-id">Замовлення #1</span>
                        <span class="px-2 py-0.5 text-xs font-bold rounded-full bg-amber-100 text-amber-800" id="track-result-status">Новий</span>
                    </div>
                    <div class="text-xs text-gray-600 space-y-1">
                        <div><strong>Клієнт:</strong> <span id="track-result-client">...</span></div>
                        <div><strong>Телефон:</strong> <span id="track-result-phone">...</span></div>
                        <div><strong>Адреса:</strong> <span id="track-result-address">...</span></div>
                        <div><strong>Сума:</strong> <span id="track-result-total" class="font-bold text-indigo-700">...</span></div>
                    </div>
                </div>

                <!-- Блок "Не знайдено" для трекінгу -->
                <div id="track-not-found" class="hidden p-4 bg-rose-50 border border-rose-200 rounded-xl text-center text-xs text-rose-700">
                    ❌ Замовлення з таким номером не знайдено в базі даних (HTTP 404).
                </div>
            </div>
        </div>

    </div>
</div>
```

---

### Крок 2. Додати логіку JavaScript в `<script>` тег `templates/api_client.html`

Встав наступний код у кінець секції `<script>`:

```javascript
    // ========================================================
    // ЧАСТИНА 2: ЗАМОВЛЕННЯ ТА ПРОМОКОДИ (ЛОГІКА НАПАРНИКА)
    // ========================================================

    const orderForm = document.getElementById('order-form');
    const orderProductSelect = document.getElementById('order-product-select');
    const orderQuantityInput = document.getElementById('order-quantity');
    const orderCouponInput = document.getElementById('order-coupon');
    const btnValidateCoupon = document.getElementById('btn-validate-coupon');
    const couponStatus = document.getElementById('coupon-status');
    const orderTotalPriceEl = document.getElementById('order-total-price');
    const orderDiscountBadge = document.getElementById('order-discount-badge');
    const btnSubmitOrder = document.getElementById('btn-submit-order');

    // Трекінг замовлення
    const trackOrderIdInput = document.getElementById('track-order-id');
    const btnTrackOrder = document.getElementById('btn-track-order');
    const trackResult = document.getElementById('track-result');
    const trackNotFound = document.getElementById('track-not-found');

    let appliedDiscount = 0; // відсоток знижки

    // Перерахунок вартості
    function calculateOrderTotal() {
        const selectedOption = orderProductSelect.options[orderProductSelect.selectedIndex];
        const basePrice = parseFloat(selectedOption.getAttribute('data-price') || 0);
        const qty = parseInt(orderQuantityInput.value) || 1;
        
        let subtotal = basePrice * qty;
        let finalPrice = subtotal;

        if (appliedDiscount > 0) {
            const discountAmount = subtotal * (appliedDiscount / 100);
            finalPrice = subtotal - discountAmount;
            orderDiscountBadge.textContent = `-${appliedDiscount}%`;
            orderDiscountBadge.classList.remove('hidden');
        } else {
            orderDiscountBadge.classList.add('hidden');
        }

        orderTotalPriceEl.textContent = `${finalPrice.toFixed(2)} ₴`;
    }

    orderProductSelect.addEventListener('change', calculateOrderTotal);
    orderQuantityInput.addEventListener('input', calculateOrderTotal);

    // 1. Асинхронна перевірка купона (POST /api/v1/coupons/validate)
    btnValidateCoupon.addEventListener('click', async () => {
        const code = orderCouponInput.value.trim().toUpperCase();
        if (!code) {
            couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
            couponStatus.textContent = 'Будь ласка, введіть код купона';
            return;
        }

        try {
            btnValidateCoupon.disabled = true;
            btnValidateCoupon.textContent = 'Перевірка...';

            const response = await fetch('/api/v1/coupons/validate', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json'
                },
                body: JSON.stringify({ code: code })
            });

            const data = await response.json();

            if (response.ok && data.valid) {
                appliedDiscount = data.discount_percent || 10;
                couponStatus.className = 'text-xs mt-1.5 text-emerald-600 font-semibold block';
                couponStatus.textContent = `✅ Промокод застосовано! Знижка: ${appliedDiscount}%`;
                calculateOrderTotal();
            } else {
                appliedDiscount = 0;
                couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
                couponStatus.textContent = `❌ ${data.error || 'Недійсний промокод'}`;
                calculateOrderTotal();
            }
        } catch (err) {
            couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
            couponStatus.textContent = '❌ Помилка з\'єднання при перевірці купона';
        } finally {
            btnValidateCoupon.disabled = false;
            btnValidateCoupon.textContent = 'Застосувати';
        }
    });

    // 2. Асинхронне створення замовлення (POST /api/v1/orders)
    orderForm.addEventListener('submit', async (e) => {
        e.preventDefault();
        hideAlert();

        const selectedProductId = parseInt(orderProductSelect.value);
        const qty = parseInt(orderQuantityInput.value) || 1;

        const payload = {
            name: document.getElementById('order-name').value.trim(),
            phone: document.getElementById('order-phone').value.trim(),
            address: document.getElementById('order-address').value.trim(),
            coupon_code: orderCouponInput.value.trim().toUpperCase() || null,
            items: [
                { product_id: selectedProductId, quantity: qty }
            ]
        };

        try {
            btnSubmitOrder.disabled = true;
            btnSubmitOrder.textContent = 'Оформлення...';

            const response = await fetch('/api/v1/orders', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json'
                },
                body: JSON.stringify(payload)
            });

            const result = await response.json();

            if (response.status === 201) {
                showAlert('success', 'Замовлення успішно оформлено!', 
                          `Створено замовлення #${result.id} на ім'я ${result.customer_name}. Загальна сума: ${result.total_price} ₴ (HTTP 201 Created).`);
                orderForm.reset();
                appliedDiscount = 0;
                couponStatus.classList.add('hidden');
                calculateOrderTotal();
            } else if (response.status === 400) {
                const errMsgs = result.details || [result.error || 'Помилка валідації замовлення'];
                showAlert('error', 'Помилка валідації замовлення (HTTP 400 Bad Request)', errMsgs);
            } else {
                throw new Error(result.error || `Помилка сервера (HTTP ${response.status})`);
            }
        } catch (err) {
            showAlert('error', 'Помилка оформлення замовлення', err.message || 'Сервер недоступний');
        } finally {
            btnSubmitOrder.disabled = false;
            btnSubmitOrder.textContent = 'Підтвердити замовлення';
        }
    });

    // 3. Асинхронний трекінг статусу замовлення (GET /api/v1/orders/<id>)
    btnTrackOrder.addEventListener('click', async () => {
        const orderId = trackOrderIdInput.value.trim();
        if (!orderId) {
            alert('Введіть номер замовлення!');
            return;
        }

        trackResult.classList.add('hidden');
        trackNotFound.classList.add('hidden');

        try {
            btnTrackOrder.disabled = true;
            btnTrackOrder.textContent = 'Пошук...';

            const response = await fetch(`/api/v1/orders/${orderId}`, {
                method: 'GET',
                headers: { 'Accept': 'application/json' }
            });

            if (response.status === 200) {
                const data = await response.json();
                document.getElementById('track-result-id').textContent = `Замовлення #${data.id}`;
                document.getElementById('track-result-status').textContent = data.status || 'Новий';
                document.getElementById('track-result-client').textContent = data.customer_name || data.name || '—';
                document.getElementById('track-result-phone').textContent = data.customer_phone || data.phone || '—';
                document.getElementById('track-result-address').textContent = data.delivery_address || data.address || '—';
                document.getElementById('track-result-total').textContent = `${Number(data.total_price || 0).toFixed(2)} ₴`;
                trackResult.classList.remove('hidden');
            } else if (response.status === 404) {
                trackNotFound.classList.remove('hidden');
            } else {
                showAlert('error', 'Помилка пошуку замовлення', `HTTP код ${response.status}`);
            }
        } catch (err) {
            showAlert('error', 'Помилка мережі', err.message);
        } finally {
            btnTrackOrder.disabled = false;
            btnTrackOrder.textContent = 'Знайти';
        }
    });
```

---

## 🧪 Сценарій перевірки перед захистом

Після додавання коду переконайся, що виконано наступні кроки:
1. Запусти сервер: `python app.py` або подвійним кліком на `run.bat`.
2. Відкрий у браузері `http://127.0.0.1:5000/api-client`.
3. **Тест промокоду:** Введи у формі промокод `SALE10` і натисни «Застосувати». Повинна з'явитися зелена плашка зі знижкою 10% і перерахуватися ціна. Спробуй ввести неіснуючий код `INVALID99` — має з'явитися червоне повідомлення.
4. **Тест замовлення:** Заповни ім'я «Іван Франко», номер «+380501234567», адресу «Львів, НП №1» та натисни «Підтвердити замовлення». Має з'явитися зелений алерт зі статусом 201 Created та присвоєним номером замовлення.
5. **Тест трекінгу:** Скопіюй цей номер замовлення, встав у поле трекінгу праворуч і натисни «Знайти». Повинна з'явитися картка із деталями та статусом замовлення.
6. **Тест 404:** Введи номер `99999` у трекінг — має з'явитися червоне повідомлення про те, що замовлення не знайдено (код 404).

---

## 🏆 Підсумок
Виконавши ці кроки, ти повністю завершиш другу половину ЛР6 (100% готовність проєкту), забезпечивши бездоганну роботу та інтеграцію фронтенду з бекендом на всіх ендпоінтах магазину!
