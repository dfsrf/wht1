<template>
  <div>
    <h2>爷爷组件-提供资金</h2>
    <Parent />
  </div>
</template>

<script setup>
import { ref, provide } from 'vue'
import Parent from './Parent.vue'

// 提供资金给所有后代组件
const funds = ref(1000)
provide('grandfatherFunds', funds)
</script>