<script setup>
    import {products} from '../data/products.js'
    import { asset } from '../utils/asset.js'
</script>

<template>
    <!-- Секция продуктов экосистемы: сетка карточек -->
    <section class="products" id="products" aria-label="Продукты экосистемы">
        <div class="container">
            <div class="products__grid">
                <article v-for="product in products" :key="product.id" class="card">
                    <!-- Медиа карточки -->
                    <div class="card__media">
                        <img v-if="product.image" :src="asset(product.image)" :alt="product.title">
                        <div v-else class="card__fallback" :style="{'--tint': product.tint}">
                            <span class="card__num">{{ product.num }}</span>
                        </div>
                    </div>

                    <!-- Тело карточки -->
                    <div class="card__body">
                        <h3 class="card__title">{{ product.title }}</h3>
                        <p class="card__text">{{ product.text }}</p>
                        <a class="card__link" :href="product.link" target="_blank" rel="noopener">Подробнее на ds24.ru ↗</a>
                    </div>

                </article>

            </div>
        </div>
    </section>
</template>

<style scoped>
    .products{
        padding: 72px 0 88px;
    }
    .products__grid{
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 26px;
    }
    .card{
        background: #fff;
        border-radius: 16px;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        box-shadow: 0 1px 2px rgba(17, 24, 39, 0.08), 0 12px 16px rgba(17, 24, 39, 0.11);
        transition: transform 0.25s, box-shadow 0.25s;
    }
    .card:hover {
        transform: translateY(-3px);
        box-shadow: 0 2px 4px rgba(17, 24, 39, 0.08), 0 18px 18px rgba(17, 24, 39, 0.15);
    }
    .card__media{
        aspect-ratio: 430 / 295;
        background-color: #fff;
    }
    .card__media img{
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
        -webkit-mask-image: linear-gradient(to bottom, black 90%, transparent 100%);
        mask-image: linear-gradient(to bottom, black 90%, transparent 100%);
    }
    .card__fallback{
        position: relative;
        width: 100%;
        height: 100%;
        display: grid;
        place-items: center;
        background: linear-gradient(
            135deg,
            color-mix(in srgb, var(--tint) 8%, #fff),
            color-mix(in srgb, var(--tint) 20%, #fff)
        );
    }

    .card__fallback::after{
        content: "";
        position: absolute;
        inset: 0;
        background-image:  radial-gradient(color-mix(in srgb, var(--tint) 22%, transparent) 1px, transparent 1px);
        background-size: 16px 16px;
    }
    .card__num{
        position: relative;
        z-index: 1;
        font-size: 64px;
        color: color-mix(in srgb, var(--tint) 55%, #fff);
    }
    .card__body{
        padding: 22px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        flex: 1;
    }
    .card__title{
        font-size: 18px;
        margin: 0;
    }
    .card__text{
        color: var(--muted);
        font-size: 14px;
        margin: 0;
        line-height: 1.5;
    }
    .card__link{
        margin-top: auto;
        color: var(--accent-dark);
        font-size: 14px;
    }
    .card__link:hover {
        text-decoration: underline;
    }
    
    @media (max-width: 760px) {
        .products{
            padding: 38px 0 54px;
        }
        .products__grid{
            grid-template-columns: 1fr;
        }
    }

</style>