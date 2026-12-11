<script setup>
    import { ref } from 'vue';
    import { faq } from '@/data/faq';

    const openId = ref(null)

    const toggle = (id) => {
        openId.value = openId.value === id ? null : id
    }
</script>

<template>
    <section class="faq" id="faq">
        <div class="container">
            <div class="section-head">
                <span class="eyebrow">Частые вопросы</span>
                <h2>Отвечаем на самые важные</h2>
            </div>

            <div class="faq__list">
                <div v-for="item in faq" :key="item.id"  class="faq-item" :class="{ open: openId === item.id }">
                    <button class="faq-item__q" :aria-expanded="openId === item.id" @click="toggle(item.id)">
                        {{ item.q }}
                        <span class="faq-icon"></span>
                    </button>

                    <div class="faq-item__body">
                        <div>
                            <p class="faq-item__a">{{ item.a }}</p>
                            <a v-if="item.link" class="faq-item__link" :href="item.link" target="_blank" rel="noopener">{{ item.linkText }}</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

</template>

<style scoped>
    .faq {
        padding: 72px 0 88px;
        background: var(--bg);
    }
    .section-head{
        margin-bottom: 32px;
    }
    .eyebrow{
        display: inline-block;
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
    .faq-item {
        border-bottom: 1px solid var(--border);
    }
    .faq-item:last-child{
        border-bottom: 1px solid var(--border);
    }
    .faq-item__q{
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 20px;
        width: 100%;
        background: none;
        border: 0;
        padding: 22px 0;
        font: inherit;
        font-size: 16px;
        font-weight: 700;
        line-height: 1.4;
        text-align: left;
        color: var(--text);
        cursor: pointer;
        transition: color 0.2s;
    }
    .faq-item.open .faq-item__q{
        color: var(--accent-dark);
    }
    .faq-icon{
        flex: none;
        width: 28px;
        height: 28px;
        border-radius: 50%;
        border: 1px solid var(--border);
        color: var(--muted);
        position: relative;
        transition: transform 0.3s ease, background 0.2s, color 0.2s, border-color 0.2s;
    }
    .faq-icon::before, .faq-icon::after {
        content: "";
        position: absolute;
        left: 50%;
        top: 50%;
        background: currentColor;
    }
    .faq-icon::before {
        width: 12px;
        height: 2px;
        transform: translate(-50%, -50%);
    }

    .faq-icon::after {
        width: 2px;
        height: 12px;
        transform: translate(-50%, -50%);
    }
    .faq-item.open .faq-icon {
        transform: rotate(45deg);
        background: var(--accent);
        border-color: var(--accent);
        color: #fff;
    }

    .faq-item__body {
        display: grid;
        grid-template-rows: 0fr;
        transition: grid-template-rows 0.35s ease;
    }

    .faq-item.open .faq-item__body {
        grid-template-rows: 1fr;
    }

    .faq-item__body > div {
        overflow: hidden;
    }

    .faq-item__a {
        margin: 0 0 24px;
        color: var(--muted);
        font-size: 14px;
        line-height: 1.65;
        max-width: 820px;
    }
    .faq-item__link {
        display: inline-block;
        margin: -8px 0 24px;
        color: var(--accent-dark);
        font-weight: 600;
        font-size: 14px;
    }
    .faq-item__link:hover {
        text-decoration: underline;
    }

    @media (max-width: 600px) {
        .faq {
            padding: 48px 0 64px;
        }

        .faq-item__q {
            font-size: 15px;
            padding: 18px 0;
        }
    }   
    @media (prefers-reduced-motion: reduce) {
        .faq-item__body, .faq-icon {
            transition: none;
        }
    }
</style>