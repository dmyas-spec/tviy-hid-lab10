# Походження запитів і уточнень

Код підготовлено в Codex за завданням лабораторної №10. Після реалізації, 3 грудня 2026 року, конфігурацію перевірено й уточнено в GitHub Copilot: https://github.com/copilot/c/7f9c2ea4-b05c-41f0-98e8-fe55e342ea08

## Фактичний запит 1

> Для навчального лендингу настільних ігор «Твій хід» згенеруй лише JavaScript ініціалізації Swiper 11 і Fancybox 5 без jQuery. HTML уже містить #reviews .reviews-swiper із шістьма .swiper-slide, .swiper-button-prev, .swiper-button-next, .swiper-pagination та три посилання [data-fancybox="games-gallery"]. Обгорни код у DOMContentLoaded. Swiper: loop, autoplay.delay 3500, speed 550, pauseOnMouseEnter, clickable pagination, одна картка за замовчуванням, дві від 768 px, три від 1024 px. Fancybox: спільний альбом, fade та zoom. Вкажи точні CDN-посилання для Swiper 11.2.10 та Fancybox 5.0.36. Не додавай інших бібліотек.

Copilot запропонував базову ініціалізацію, але `showClass` / `hideClass` задавали ефекти відкриття й закриття Fancybox, а не fade між зображеннями. Тому надіслано уточнення.

## Фактичний запит 2

> Уточни конфігурацію: для fade між зображеннями Fancybox v5 використай Carousel: { transition: "fade", infinite: true } та Images: { zoom: true, Panzoom: { maxScale: 3 } }. Для Swiper додай disableOnInteraction:false, spaceBetween:24, keyboard і українські a11y-підписи. Передбач відсутність CDN, prefers-reduced-motion та кнопку #reviews-autoplay для явної паузи. Не приховуй контент, якщо бібліотека не завантажилася. Поясни різницю speed та autoplay.delay і навіщо шість слайдів при трьох видимих картках. Покажи уточнений JS.

У фінальному коді застосовано `Carousel.transition="fade"`, `Images.Panzoom.maxScale=3`, паузу, фокус і `prefers-reduced-motion`. Реальні CDN-бібліотеки перевірено у браузері. Це документує перевірку вже підготовленого коду, а не створює неправдивої хронології «Copilot → код».

Фактично виконані уточнення: шість слайдів для loop на десктопі; 1/2/3 картки; кнопка паузи та клавіатурний фокус; prefers-reduced-motion; незалежне підключення Fancybox; три різні оригінали з №3; завантаження Windy після натискання. Перевірки й історія Git фіксують результат цих змін.
