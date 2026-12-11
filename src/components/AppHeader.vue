<script setup>
import UiButton from './UiButton.vue';
import logo from '../assets/logo.svg';
</script>

<template>
    <div class="header">
        <div class="container header__inner">

            <!--Лого-->
            <a href="#top" class="logo">
                <img :src="logo" alt="Диспетчер 24" height="40px">

            </a>

            <!--Якоря-->
            <nav class="nav">
                <a href="#system">О системе</a>
                <a href="#products">Продукты</a>
                <a href="#roles">Для кого</a>
                <a href="#faq">FAQ</a>
            </nav>

            <!--Кнопки переходов-->
            <div class="header__actions">
                <a class="header__badge" href="https://ds24.ru" target="_blank">Основной сайт↗</a>
                <a class="header__phone" href="tel:88002221756" >8 (800) 222-17-56</a>
                <UiButton href="https://ds24.ru" variant="primary">Попробовать</UiButton>
            </div>
        </div>
    </div>
</template>


<style scoped>
    /* Шапка */
    .header{
        position: sticky;
        top: 0;
        z-index: 40;
        background: rgba(255, 255, 255, 0.86);
        backdrop-filter: blur(10px);
        border-bottom: 1px solid var(--border);
    }
    .header__inner{
        display: flex;
        align-items: center;
        gap: 26px;
        height: 68px;
    }



    .logo {
        display: flex;
        align-items: center;
        text-decoration: none;
    }

    .logo img {
        height: 40px;
        width: auto;
    }

    /* Навигация */
    nav{
        display: flex;
        gap: 22px;
    }
    nav a:hover{
        color: var(--text);
    }
    .header__actions{
        margin-left: auto;
        display: flex;
        align-items: center;
        gap: 16px;
    }


    .header__badge{
        font-size: 14px;
        color: var(--accent-dark);
        background: var(--bg);
        border: 1px solid var(--accent-line);
        padding: 6px 11px;
        border-radius: 100px;
        text-decoration: none;
        white-space: nowrap;
        transition: background 0.2s;
    }
    .header__badge:hover{
        background: var(--accent-dark);
        color: var(--bg);
    }
    .header__phone {
        color: var(--text);
        text-decoration: none;
        font-weight: 800;
        font-size: 14px;
        white-space: nowrap;
    }
    /* Адаптив */
    
    @media (max-width: 1020px) {
        .nav {
            display: none;
        }
    }

    @media (max-width: 600px) {
        .header__badge {
            display: none;
        }
    }

    @media (max-width: 480px) {
        .header__phone {
            display: none;
        }
    }
</style>