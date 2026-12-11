<script setup>
    import logo from '../assets/logo.svg'

    const year = new Date().getFullYear()

    const toTop = () => {
        window.scrollTo({ top:0, behavior: 'smooth'})
    }
</script>

<template>
    <footer>
        <div class="container">
            <div class="footer__grid">

                <!-- Колонка 1: логотип и слоган -->
                <div class="footer__col">
                    <a class="footer__logo" href="#">
                        <img :src="logo" alt="Диспетчер 24">
                    </a>
                    <p class="footer__tagline">Контакт-центр и цифровая экосистема для ЖКХ.</p>
                </div>
                <!-- Колонка 2: якорные ссылки по странице -->
                <nav class="footer__col" aria-label="Разделы страницы">
                    <h4>разделы</h4>
                    <a class="footer__link" href="#ecosystem">О системе</a>
                    <a class="footer__link" href="#products">Продукты</a>
                    <a class="footer__link" href="#roles">Для кого</a>
                    <a class="footer__link" href="#trust">Нам доверяют</a>
                    <a class="footer__link" href="#reviews">Отзывы</a>
                    <a class="footer__link" href="#faq">Вопросы</a>
                </nav>
                <!-- Колонка 3: ссылки на продукты основного сайта -->
                <nav class="footer__col" aria-label="Продукты на основном сайте">
                    <h4>Продукты</h4>
                    <a class="footer__link" href="https://ds24.ru" target="_blank" rel="noopener">Контакт-центр ДС24</a>
                    <a class="footer__link" href="https://ds24.ru" target="_blank" rel="noopener">Электронный журнал</a>
                    <a class="footer__link" href="https://ds24.ru/crm-zhkh/platforma/" target="_blank" rel="noopener">CRM-платформа</a>
                    <a class="footer__link" href="https://ds24.ru" target="_blank" rel="noopener">Приложение жителя</a>
                    <a class="footer__link" href="https://ds24.ru" target="_blank" rel="noopener">Приёмка помещений</a>
                </nav>
                <!-- Колонка 4: контакты и соцсети -->
                <div class="footer__col">
                    <h4>Контакты</h4>
                    <a class="footer__phone" href="tel:88002221756">8 (800) 222-17-56</a>
                    <p class="footer__note">Единый номер для РФ, звонок бесплатный</p>
                    <a class="footer__link" href="https://help.ds24.ru/" target="_blank" rel="noopener">База знаний help.ds24.ru</a>
                    <a class="footer__link" href="https://vk.ru/ds24ru" target="_blank" rel="noopener">Мы во ВКонтакте</a>
                    <a class="footer__link" href="https://ds24.ru" target="_blank" rel="noopener">Основной сайт ds24.ru</a>
                </div>
                <!-- Нижняя полоса: копирайт, политика, кнопка наверх -->
                <div class="footer__bar">
                    <span class="footer__legal">
                        © {{ year }} ООО «Удобные решения» ·
                        <a href="#">Политика обработки персональных данных</a>
                        <button class="footer__top" type="button" @click="toTop"> ↑ Наверх</button>
                    </span>
                </div>
            </div>
        </div>
    </footer>
</template>

<style scoped>
    /* Футер: фон, верхняя граница */
    footer{
        background: var(--bg-alt);
        border-top: 1px solid var(--border);
    }
    /* Сетка колонок */
    .footer__grid{
        display: grid;
        grid-template-columns: 1.4fr 1fr 1fr 1.2fr;
        gap: 40px;
        padding: 56px 0 40px;
    }
    .footer__logo img{
        height: 34px;
        width: auto;
        display: block;
    }
    .footer__tagline{
        margin: 0 0 12px;
        font-size: 13px;
        font-weight: 800;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: var(--text);
    }
    /* Ссылки в колонках */
    .footer__link{
        display: block;
        padding: 5px 0;
        color: var(--muted);
        font-size: 14px;
        text-decoration: none;
        transition: color 0.2s;
    }
    .footer__link:hover{
        color: var(--accent-dark);
    }

    .footer__phone{
        font-size: 17px;
        font-weight: 800;
        color: var(--text);
        text-decoration: none;
        transition: color 0.2s;
    }
    .footer__phone:hover {
        color: var(--accent-dark);
    }
    .footer__note {
        margin: 4px 0 8px;
        color: var(--muted);
        font-size: 12.5px;
    }
    /* Нижняя полоса: копирайт, политика, кнопка наверх */
    .footer__bar {
        border-top: 1px solid var(--border);
        padding: 18px 0;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 16px;
        flex-wrap: wrap;
    }
    .footer__legal {
        color: var(--muted);
        font-size: 12.5px;
    }

    .footer__legal a {
        color: inherit;
        text-decoration: none;
    }

    .footer__legal a:hover {
        color: var(--accent-dark);
    }
    .footer__top {
        background: none;
        border: 0;
        padding: 0;
        color: var(--muted);
        font: inherit;
        font-size: 13px;
        cursor: pointer;
        transition: color 0.2s;
        margin-left: 5px;
    }
    .footer__top:hover {
        color: var(--accent-dark);
    }

    /* Адаптив */
    @media (max-width: 900px) {
        .footer__grid {
            grid-template-columns: 1fr 1fr;
            gap: 32px;
            padding: 44px 0 32px;
        }
    }
    @media (max-width: 560px) {
        .footer__grid {
            grid-template-columns: 1fr;
            gap: 28px;
        }

        .footer__bar {
            flex-direction: column;
            align-items: flex-start;
            gap: 8px;
        }
    }
</style>