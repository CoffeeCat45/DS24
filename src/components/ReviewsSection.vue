<script setup>
    import { onBeforeUnmount, onMounted, ref } from 'vue';
    import { asset } from '@/utils/asset';
    import { reviews } from '@/data/reviews';

    // Ссылки на DOM-элементы и флаг появления секции
    const track = ref(null)
    const section = ref(null)
    const visible = ref(false)
    let timer = null
    let observer = null

    // Инициалы имени для аватара-заглушки
    const initials = (name) => name.split(' ').map(w => w[0]).join('')

    // Скролл слайдера
    const move = (dir) => {
    const el = track.value
    if (!el) return
    const card = el.firstElementChild
    const step = card ? card.getBoundingClientRect().width + 20 : el.clientWidth
    const max = el.scrollWidth - el.clientWidth
    const atEnd = el.scrollLeft >= max - 8
    const atStart = el.scrollLeft <= 8
    if (dir === 1 && atEnd) {
        el.scrollTo({ left: 0, behavior: 'smooth' })
        return
    }
    if (dir === -1 && atStart) {
        el.scrollTo({ left: max, behavior: 'smooth' })
        return
    }
    el.scrollBy({ left: dir * step, behavior: 'smooth' })
    }

    // Остановка и запуск автопрокрутки
    const stop = () => {
    if (timer) clearInterval(timer)
    timer = null
    }

    const start = () => {
    stop()
    timer = setInterval(() => move(1), 5000)
    }

    onMounted(() => {
        start()

        // Анимация появления при скролле
        observer = new IntersectionObserver(
            ([entry]) => {
                if (entry.isIntersecting){
                    visible.value = true
                    observer.disconnect()
                }
            },
            { threshold: 0.15 }
        )
        if (section.value) observer.observe(section.value) 

    })
    onBeforeUnmount(() => {
        stop()
        observer?.disconnect()
    })


</script>

<template>
    <!-- Секция отзывов -->
    <section class="reviews" id="reviews" ref="section">
        <div class="container">
            <div class="section-head">
                <span class="eyebrow">Отзывы клиентов</span>
                <h2>Что говорят руководители управляющих компаний</h2>
            </div>
            <!-- Слайдер -->
            <div class="slider" @mouseenter="stop" @mouseleave="start">
                <button class="nav" aria-label="Предыдущие отзывы" @click="move(-1)">&lt;</button>

                <div class="track" ref="track">
                    <article v-for="(review, i) in reviews" :key="review.id" class="review" :class="{ 'review--visible': visible }" :style="{ transitionDelay: `${i * 120}ms` }">
                        <div class="review__head">
                            <span class="ava">
                                <img v-if="review.photo" :src="asset(review.photo)" :alt="review.name">
                                <template v-else>{{ initials(review.name) }}</template>
                            </span>
                            <div class="who">
                                <b>{{ review.name }}</b>
                                <small v-if="review.role" class="role">{{ review.role }}</small>
                                <small>{{ review.company }} · {{ review.city }}</small>
                            </div>
                        </div>
                        <p class="review__quote">{{ review.quote }}</p>
                    </article>
                </div>

                <button class="nav" aria-label="Следующие отзывы" @click="move(1)">&gt;</button>
            
            </div>
        </div>
    </section>


</template>

<style scoped>
    .reviews{
        padding: 72px 0 88px;
        background: var(--bg-alt);
    }
    .slider{
        display: flex;
        align-items: center;
        gap: 14px;
    }
    .nav{
        position: relative;
        z-index: 1;
        flex: none;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        border: 1px solid var(--border);
        background-color: #fff;
        color: var(--muted);
        font-size: 18px;
        display: grid;
        place-items: center;
        cursor: pointer;
        transition: border-color 0.2s, color 0.2s, background 0.2s;
    }
    .nav:hover{
        border-color: var(--accent-line);
        background: var(--accent-soft);
        color: var(--accent-dark);
    }   
    .track {
        flex: 1;
        display: flex;
        gap: 24px;
        overflow-x: auto;
        scroll-snap-type: x mandatory;
        scroll-padding-inline: 12px;
        scrollbar-width: none;
        padding: 10px 12px 20px;
        margin: -10px 0 -20px;
    }
    .track::-webkit-scrollbar {
        display: none;
    }
    .review {
        flex: 0 0 calc((100% - 48px) / 3);
        scroll-snap-align: start;
        background: #fff;
        border-radius: 16px;
        padding: 24px;
        box-shadow: 0 1px 2px rgba(17, 24, 39, 0.04), 0 4px 12px rgba(17, 24, 39, 0.06);
        display: flex;
        flex-direction: column;
        gap: 16px;


        /* Начальное состояние — спрятано в центре */
        opacity: 0;
        transform: scale(0.6) translateY(20px);
        transition: opacity 0.7s ease, transform 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);
        will-change: opacity, transform;
    }
    .review--visible {
        opacity: 1;
        transform: scale(1) translateY(0);
    }
    .review__head{
        display: flex;
        align-items: center;
        gap: 14px;
    }
    .ava{
        flex: none;
        width: 80px;
        height: 80px;
        border-radius: 50%;
        overflow: hidden;
        display: grid;
        place-items: center;
        font-weight: 800;
        font-size: 16px;
        background-color: var(--bg-alt);
    }
    .ava img{
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
    }
    .who b{
        display: block;
        font-size: 15px;
        font-weight: 700;
    }
    .who small{
        display: block;
        color: var(--muted);
        font-size: 13px;
        line-height: 1.45;
    }
    .who .role{
        color: var(--accent-dark);
        font-weight: 800;
    }
    .review__quote{
        margin: 0;
        flex: 1;
        color: var(--text);
        font-size: 15px;
        line-height: 1.6;
    }

    /* Адаптив */
    @media (max-width: 960px) {
        .review {
            flex-basis: calc((100% - 24px) / 2);
        }
    }
    @media (max-width: 600px) {
        .reviews {
            padding: 48px 0 64px;
        }

        .review {
            flex-basis: 100%;
        }
        .nav {
            display: none;
        }

        .slider {
            gap: 0;
        }
    }
    
</style>