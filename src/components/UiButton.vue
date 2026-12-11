<script setup>
    defineProps({
        
        variant: {type: String, default: 'primary'},
        href: {type: String, default: '#'},
    })



</script>


<template>

    <a :class="`btn btn--${variant}`" :href="href">
        <slot />
    </a>
</template>


<style scoped>
.btn{
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 13px 22px;
  border-radius: 10px;
  border: 1px solid transparent;
  font: inherit;
  font-weight: 700;
  font-size: 15px;
  text-decoration: none;
  cursor: pointer;
  transition: background .2s, border-color .2s, color .2s, transform .2s;
}
.btn--primary{
  background: #2563EB;
  color: #fff;
}
.btn--primary:hover{
  background: #1D4ED8;
  transform: translateY(-1px);
}

.btn--secondary{
  background: #fff;
  border-color: #E5E7EB;
  color: #111827;
}
.btn--secondary:hover{
  border-color: #2563EB;
  background: #ebeaf1;
}

</style>