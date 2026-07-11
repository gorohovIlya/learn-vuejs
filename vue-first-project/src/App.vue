<template>
  <div>
    <div>Секунд прошло: {{ counter }}</div>
    <div>
      <span v-bind:title="message">
          Наведи на меня курсор на секунду чтобы 
          увидеть динамически связанное значение title!
      </span>
    </div>  
  </div>
</template>

<script>
export default {
  data() {
    return {
      counter: 0,
      message: 'Страница загружена ' + new Date().toLocaleString()
    }
  },
  mounted() {
    setInterval(() => {
      this.counter++
    }, 1000)
  }
}
</script>
