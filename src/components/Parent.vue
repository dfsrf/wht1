<template>
  <div>
    <h3>父组件</h3>
    
    <!-- 显示从爷爷组件接收的资金 -->
    <div>
      <p>从爷爷组件接收到的资金：{{ receivedFunds }} <button @click="increaseFunds">单击按钮增加资金</button></p>
    </div>
    
    <div>+++++++++</div>
    
    <!-- 显示父组件的值 -->
    <div>
      <p>父组件当前的值为：{{ parentValue }}</p>
      <p>count的值为：{{ childCount }}</p>
    </div>
    
    <div>+++++++++</div>
    
    <!-- 包含子组件 -->
    <Child 
      :initialValue="initialValue" 
      @update-parent="handleUpdateParent"
    />
  </div>
</template>

<script setup>
import { ref, inject } from 'vue'
import Child from './Child.vue'

// 从爷爷组件接收资金
const receivedFunds = inject('grandfatherFunds')

// 增加资金
const increaseFunds = () => {
  receivedFunds.value += 1000
}

// 父组件自身的值（初始为36）
const parentValue = ref(36)

// 从子组件接收的值（初始为14）
const childCount = ref(14)

// 传递给子组件的初始值
const initialValue = ref(1)

// 处理子组件更新父组件的请求
const handleUpdateParent = (value) => {
  parentValue.value += value
  childCount.value += value
}
</script>