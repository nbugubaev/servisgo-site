<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ServisGo — Ремонт коммерческого оборудования</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f9f9f9; color: #333; }
    header { background: #004080; color: white; padding: 40px 20px; text-align: center; }
    header h1 { margin: 0; font-size: 32px; }
    header p { font-size: 18px; margin-top: 10px; }
    .btn { display: inline-block; margin: 15px 10px; padding: 12px 20px; background: #ff6600; color: white; text-decoration: none; border-radius: 5px; cursor: pointer; }
    section { max-width: 1000px; margin: auto; padding: 40px 20px; background: white; margin-top: 20px; border-radius: 8px; }
    h2 { color: #004080; }
    .features, .services, .steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
    .feature, .service, .step { background: #f1f5f9; padding: 20px; border-radius: 8px; }
    footer { background: #004080; color: white; text-align: center; padding: 20px; margin-top: 30px; }
    form { background: #f1f5f9; padding: 20px; border-radius: 8px; margin-top: 20px; }
    form input, form select, form textarea { width: 100%; padding: 10px; margin-top: 10px; border-radius: 5px; border: 1px solid #ccc; }
    form button { background: #ff6600; color: white; padding: 12px; border: none; border-radius: 5px; cursor: pointer; margin-top: 10px; }
    form button:hover { background: #e65c00; }
  </style>
</head>
<body>

<header>
  <h1>Вернём оборудование в строй за 24 часа</h1>
  <p>Срочный ремонт и обслуживание коммерческой техники с гарантией до 12 месяцев</p>
  <button class="btn" onclick="document.getElementById('orderForm').scrollIntoView({behavior: 'smooth'})">Вызвать мастера</button>
  <a href="https://wa.me/77066914084" class="btn">Написать в WhatsApp</a>
</header>

<section>
  <h2>Почему выбирают ServisGo</h2>
  <div class="features">
    <div class="feature">Опыт более 10 лет</div>
    <div class="feature">Выезд мастера в день обращения</div>
    <div class="feature">Бесплатная диагностика</div>
    <div class="feature">Гарантия до 12 месяцев</div>
  </div>
</section>

<section>
  <h2>Отзывы клиентов</h2>
  <p>«Сломался холодильный шкаф в кафе. ServisGo приехали через час, всё починили, дали гарантию. Теперь только к ним!» — Айгуль, владелица кофейни</p>
</section>

<section>
  <h2>Наши услуги</h2>
  <div class="services">
    <div class="service">Ремонт кондиционеров</div>
    <div class="service">Ремонт холодильного оборудования</div>
    <div class="service">Ремонт ледогенераторов</div>
    <div class="service">Ремонт конденсаторов</div>
    <div class="service">Ремонт нестандартной техники</div>
  </div>
</section>

<section>
  <h2>Как мы работаем</h2>
  <div class="steps">
    <div class="step">1. Вы оставляете заявку</div>
    <div class="step">2. Звонок за 5 минут</div>
    <div class="step">3. Выезд мастера в тот же день</div>
    <div class="step">4. Ремонт и проверка</div>
    <div class="step">5. Гарантия и поддержка</div>
  </div>
</section>

<section>
  <h2>О компании</h2>
  <p>ServisGo — команда профессионалов по ремонту коммерческого оборудования. Работаем по Астане и всему Казахстану. Нам доверяют десятки кафе, ресторанов, складов и магазинов.</p>
</section>

<section id="orderForm">
  <h2>Вызвать мастера</h2>
  <form onsubmit="sendWhatsApp(event)">
    <label>Тип оборудования</label>
    <select id="equipment" required>
      <option value="">Выберите...</option>
      <option>Кондиционер</option>
      <option>Холодильник</option>
      <option>Льдогенератор</option>
      <option>Конденсатор</option>
      <option>Другое</option>
    </select>

    <label>Проблема</label>
    <textarea id="problem" rows="3" placeholder="Опишите проблему..." required></textarea>

    <label>Ваш телефон</label>
    <input type="tel" id="phone" placeholder="+7..." required>

    <button type="submit">Отправить в WhatsApp</button>
  </form>
</section>

<footer>
  <p>Телефон: +7 706 691 40 84 | WhatsApp: +7 706 691 40 84</p>
  <p>Адрес: Астана</p>
</footer>

<script>
function sendWhatsApp(event) {
  event.preventDefault();
  const equipment = document.getElementById('equipment').value;
  const problem = document.getElementById('problem').value;
  const phone = document.getElementById('phone').value;
  const message = `Здравствуйте! Нужен ремонт.\nТип оборудования: ${equipment}\nПроблема: ${problem}\nТелефон: ${phone}`;
  window.open(`https://wa.me/77066914084?text=${encodeURIComponent(message)}`, '_blank');
}
</script>

</body>
</html>
