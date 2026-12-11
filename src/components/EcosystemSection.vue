<script setup>
    import ecosystem from '../assets/uslugi.jpg'

</script>

<template>
    <!-- Секция-баннер с изображением экосистемы -->
    <section class="ecosystem" id="system">
        <div class="container">
            <div class="ecosystem__image">
                <img :src="ecosystem" alt="Экосистема Диспетчер 24">
            </div>
        </div>
    </section>
</template>

<style scoped>
    .ecosystem{
        padding: 10px 0 60px;
        background: var(--bg);
    }
    .ecosystem__image{
        display: flex;
        justify-content: center;
    }
    .ecosystem__image img {
        width: 100%;
        max-width: 650px;
        height: auto;
    }
    
    /* Мобильный: убираем отступы */
    @media (max-width: 600px) {
    .ecosystem {
        padding: 0;
    }
}

</style>