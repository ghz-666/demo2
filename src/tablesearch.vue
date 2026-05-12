<template>
   <el-form :model="formdata" >
    <el-form-item :label="item.label" v-for="item in formItem" :key="item.prop">
      <component :is="item.comp" v-model="formdata[item.prop]" :placeholder="item.placeholder" >
    <template v-if="item.comp === 'el-select'">
        <el-option label="全部" value=""/>
        <el-option v-for="option in item.options" :key="option.value" :label="option.label" :value="option.value" />
    </template>
    </component>
    </el-form-item>
    <el-button @click="search">搜索</el-button>
    <el-button @click="reset">重置</el-button>
  </el-form>
</template>

<script setup>
import { ref,reactive,onMounted  } from 'vue'
defineProps({
  formItem: {
    type: Array,
    default: () => []
  }
})
const formdata = reactive({
})
const emit = defineEmits(['submit'])
const reset=()=>{
    formdata.title=''
    formdata.status=''
}
const search=()=>{
    emit('submit',formdata)
}
</script>

<style lang="scss" scoped>

</style>