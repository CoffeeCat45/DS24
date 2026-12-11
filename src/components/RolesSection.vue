<script setup>
    import {roles} from '../data/roles'
    import { asset } from '../utils/asset.js'
</script>
<template>
    <!-- Секция «Для кого» -->
    <section class="roles" id="roles" aria-label="Кому подходит сервис">
        <div class="container">
            <div class="section-head">
                <span class="eyebrow">Для кого</span>
                <h2>Кому подходит наш сервис</h2>
            </div>
            <div class="roles__grid">
                <!-- Карточка роли -->
                <div v-for="role in roles" :key="role.id" class="role">
                    <div class="role__photo">
                        <img v-if="role.image" :src="asset(role.image)" :alt="role.title">
                        <div v-else class="person"></div>
                    </div>
                    <p class="role__name">{{ role.title }}</p>
                    <p class="role__line">{{ role.line }}</p>
                </div>
            </div>
        </div>
    </section>


</template>

<style scoped>
    .roles{
        padding: 72px 0 88px;
        background: var(--bg-alt);
    }
    .roles__grid{
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 22px;
    }
    .role{
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
    }
    .role__photo{
        width: clamp(200px, 80%, 280px);
        aspect-ratio: 1;
        border-radius: 50%;
        overflow: hidden;
        position: relative;
        margin-bottom: 18px;
        background: #fff;
    }
    .role__photo img{
        position: absolute;
        inset: 0;
        transition: transform 0.35s ease;
        width: 100%; 
        height: 100%; 
        object-fit: cover;
    }
    .person{
        position: absolute;
        inset: 0;
        transition: transform 0.35s ease;
    }
    
    .role:hover .person, .role:hover img{
        transform: scale(1.05);
    }
    .role__name{
        font-size: 17px;
        margin: 0 0 6px;
        transition: color 0.2s;
        font-weight: 800
    }
    .role:hover .role__name{
        color: var(--accent-dark);
    }
    .role__line{
        margin: 0;
        color: var(--muted);
        font-size: 14px;
        line-height: 1.5;
        text-align: center;
        max-width: 250px;
    }

    /* Адаптив */
    @media (max-width: 860px) {
        .roles__grid{
            grid-template-columns: repeat(2, 1fr);
            gap: 32px 22px;
        }
    }
    @media (max-width: 560px) {
        .roles{
            padding: 48px 0 64px;
        }
        .roles__grid{
            grid-template-columns:1fr;
        }
    }
    
</style>