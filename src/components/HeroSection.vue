<script setup>
    import UiButton from './UiButton.vue';
    import hero from '../assets/hero.jpg';
</script>


<template>
    <section class="hero">
        <div class="container hero__inner">

            <!--Левая колона с текстом-->
            <div class="hero__content">

                <span class="badge">
                    Соответствует Постановлению РФ № 331
                </span>

                <h1>Контакт-центр и цифровая экосистема для ЖКХ</h1>
                <p class="hero__sub">
                    Диспетчер 24 принимает обращения жителей 24/7, снижает нагрузку на УК до 40% и экономит бюджет. Мобильные приложения для жителей и исполнителей — бесплатно.
                </p>

                <div class="hero__actions">
                    <UiButton href="https://ds24.ru" variant="primary">Попробовать бесплатно</UiButton>
                    <UiButton href="https://rutube.ru/video/c32bba0dcd9a836ad94ec3f0661464d6/" variant="secondary">Видео о сервисе</UiButton>
                </div>
            </div>

            <!--Правая колона с картинкой -->
            <div class="hero__visual">
                <img :src="hero" alt="Интерфейс Диспетчер 24">
            </div>
        </div>
    </section>
</template>


<style scoped> 
    .hero{
        padding: 76px 0 88px;
    }
    .hero__inner{
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 56px;
        align-items: center;
    }
    .hero__content{
        display: flex;
        flex-direction: column;
        gap: 20px;
    }
    .hero h1{
        font-size: clamp(30px, 4vw, 52px);
        line-height: 1.1;
        font-weight: 800;
        margin: 0;
    }

    .hero__sub{
        color: var(--muted);
        font-size: 17px;
        line-height: 1.6;
        margin: 0;
        max-width: 520px;
    }
    .hero__actions{
        display: flex;
        gap: 14px;
        margin-top: 10px;
    }
    .hero__visual img{
        width: 100%;
        height: auto;
        border-radius: 16px;
        /*box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);*/
        -webkit-mask-image: linear-gradient(to bottom, black 90%, transparent 100%);
        mask-image: linear-gradient(to bottom, black 90%, transparent 100%);
    }


    .badge {
        color: var(--muted);
        font-size: 14px;
    }

    @media (max-width: 900px) {
        .hero__inner{
            grid-template-columns: 1fr;
            gap: 36px;
        }
        .hero{
            padding: 56px 0 64px;
        }
    }

</style>