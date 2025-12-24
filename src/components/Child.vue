<template>
  <div>
    <h4>子组件</h4>
    
    <p>初始值为：{{ props.initialValue }}</p>
    
    <!-- 按钮和分隔符 -->
    <div>
      <button @click="updateParent">加n</button>  
      ++++++++
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  initialValue: {
    type: Number,
    default: 1
  }
})

const emit = defineEmits(['update-parent'])

// 按钮点击事件
const updateParent = () => {
  // 当按钮被点击时，向父组件发送更新
  emit('update-parent', 1)
}
</script>