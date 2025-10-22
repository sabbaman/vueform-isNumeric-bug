
<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const form$ = ref(null)

onMounted(async () => {
  form$.value.load({hello_world:"300"})
})
</script>
<template>
  <div>
    <Vueform ref="form$">
      <TextElement name="hello_world" label="Hello" placeholder="World" :rules="['max:250']"/>
    </Vueform>
  </div>
</template>