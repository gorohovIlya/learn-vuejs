<template>
  <div>
    <span v-bind:title="message">
        Наведи на меня курсор на секунду чтобы 
        увидеть динамически связанное значение title!
    </span>
  </div>
</template>

<script>
export default {
    data() {
        return {
            message: 'Страница загружена ' + new Date().toLocaleString()
        }
    }
}
</script>