<script setup>
    import { stats, clients } from '../data/trust.js'
    import { onBeforeUnmount, onMounted, ref } from 'vue'
    import { asset } from '../utils/asset.js'

    const track = ref(null)
    let timer = null

    const move = (dir) => {
        const el = track.value
        if (!el) return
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
        el.scrollBy({ left: dir * (el.clientWidth / 2), behavior: 'smooth' })
    }

    const stop = () => {
        if (timer) clearInterval(timer)
        timer = null
    }

    const start = () => {
        stop()
        timer = setInterval(() => move(1), 4000)
    }

    onMounted(start)
    onBeforeUnmount(stop)
</script>
<template>
    <section class="trust" id="trust">
        <div class="container">
            <div class="section-head">
                <span class="eyebrow">Нам доверяют</span>
                <h2>Высокая оценка участников рынка и экспертов</h2>
                <p class="section-sub">Цифры, которые проверяются на каждом отчёте: срок, качество, довольный житель.</p>
            </div>

            <div class="stats">
                <div v-for="stat in stats" :key="stat.label" class="stat">
                    <b>{{ stat.value }} <span v-if="stat.suffix">{{ stat.suffix }}</span> </b>
                    <div class="stat__rule"></div>
                    <p>{{ stat.label }}</p>
                </div>
            </div>

            <div class="clients" @mouseenter="stop" @mouseleave="start">
                <button class="clients__btn" aria-label="Предыдущие компании" @click="move(-1)" >&lt;</button>

                <div class="clients__track" ref="track">
                    <div v-for="client in clients" :key="client.alt" class="client">
                        <img :src="asset(client.src)" :alt="client.alt">
                    </div>
                </div>

                <button class="clients__btn" aria-label="Следующие компании" @click="move(1)" >&gt;</button> 
            </div>

        </div>
    </section>

</template>


<style scoped>
    .trust{
        padding: 72px 0 88px;
        background: var(--bg);
    }
    .section-head{
        margin-bottom: 44px;
    }
    .eyebrow {
        display: inline-block;
        font-size: 12.5px;
        font-weight: 700;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: var(--accent-dark);
        margin-bottom: 14px;
    }

    .section-head h2{
        font-size: clamp(26px, 3.2vw, 38px);
        line-height: 1.15;
        font-weight: 800;
        letter-spacing: -0.02em;
        margin: 0;
    }
    .section-sub {
        color: var(--muted);
        font-size: 16px;
        line-height: 1.65;
        margin: 14px 0 0;
        max-width: 720px;
    }
    .stats {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 40px;
        margin-bottom: 56px;
    }

    .stat b {
        display: flex;
        align-items: baseline;
        gap: 3px;
        font-size: clamp(36px, 4vw, 56px);
        font-weight: 800;
        letter-spacing: -0.03em;
    }
    .stat b span {
        color: var(--accent);
        font-size: 0.55em;
        font-weight: 800;
    }
    .stat__rule {
        width: 28px;
        height: 3px;
        background: var(--accent);
        margin: 14px 0;
        transition: width 0.3s ease;
    }
    .stat:hover .stat__rule {
        width: 56px;
    }
    .stat p {
        margin: 0;
        color: var(--text);
        font-weight: 600;
        font-size: 14px;
        line-height: 1.5;
        max-width: 240px;
    }
    .clients{
        display: flex;
        align-items: center;
        gap: 14px;
    }
    .clients__btn {
        flex: none;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        border: 1px solid var(--border);
        background: #fff;
        color: var(--muted);
        font-size: 18px;
        display: grid;
        place-items: center;
        cursor: pointer;
        transition: border-color 0.2s, color 0.2s, background 0.2s;
    }

    .clients__btn:hover {
        border-color: var(--accent-line);
        background: var(--accent-soft);
        color: var(--accent-dark);
    }

    .clients__track {
        flex: 1;
        display: flex;
        overflow-x: auto;
        scroll-snap-type: x mandatory;
        scrollbar-width: none;
        padding: 4px;
    }
    .clients__track::-webkit-scrollbar {
        display: none;
    }

    .client {
        flex: 0 0 calc(25% - 12px);
        height: 72px;
        display: grid;
        place-items: center;
        border-left: 1px solid var(--border);
        border-right: 1px solid var(--border);
        background: #fff;
        padding: 0 12px;
        scroll-snap-align: start;
        transition: border-color 0.2s;
    }
    .client:hover {
        border-color: #cbd5e1;
    }

    .client img {
        max-height: 60px;
        width: auto;
        max-width: 82%;
        object-fit: contain;
    }
    @media (max-width: 960px) {
        .stats {
            grid-template-columns: repeat(2, 1fr);
            gap: 32px;
        }

        .client {
            flex-basis: calc(33.3% - 11px);
        }
    }

    @media (max-width: 560px) {
        .trust {
            padding: 48px 0 64px;
        }

        .stats {
            grid-template-columns: 1fr;
            gap: 28px;
        }

        .client {
            flex-basis: calc(50% - 8px);
        }
    }
</style>