<template>
    <tablesearch :form-item="formItem" @submit="handlesubmit" />
  <el-table :data="tableData" border style="width: 100%">
    <el-table-column prop="createdAt" label="创建时间" width="180" />
    <el-table-column prop="title" label="标题" width="180" />
    <el-table-column prop="category" label="分类" />
    <el-table-column  label="状态" >
      <template #default="scope">
        <el-button v-if="scope.row.status===1" type="primary">已发布</el-button>
        <el-button v-else type="primary">草稿</el-button>
      </template>
    </el-table-column>
  </el-table>
  <el-pagination
    :page-size="pagination.pageSize"
    :pager-count="11"
    layout="prev, pager, next"
    :total="pagination.total"
    @current-change="handleChange"
  />
</template>

<script setup>
import tablesearch from './tablesearch.vue'
import { ref,reactive,onMounted } from 'vue'
const formItem = [
  { comp: 'el-input', prop: 'title', label: '标题', placeholder: '请输入标题' },
  { comp: 'el-select', prop: 'status', label: '状态', placeholder: '请选择状态', options: [
    { label: '已发布', value: 1 },
    { label: '草稿', value: 0 }
  ]}
]
const handlesubmit=async(data)=>{
    const params={
    pageNum: pagination.currentPage,
    pageSize: pagination.pageSize,
    ...data
    }
    const res=await mockArticlePage(params)
    tableData.value=res.records
    pagination.total=res.total
    console.log(res)
}
onMounted(()=>{
    handlesubmit()
})
const tableData = ref([])
const pagination=reactive({
  currentPage:1,
  pageSize:4,
  total:0
})
const handleChange=(val)=>{
  pagination.currentPage=val
  handlesubmit()
}
const mockList = [
  {
    id: 1,
    title: '如何缓解焦虑',
    category: '心理科普',
    status: 1,
    readCount: 120,
    createdAt: '2026-05-12'
  },
  {
    id: 2,
    title: '睡眠不好怎么办',
    category: '睡眠健康',
    status: 0,
    readCount: 85,
    createdAt: '2026-05-10'
  },
  {
    id: 3,
    title: '情绪低落时如何调整',
    category: '情绪管理',
    status: 1,
    readCount: 210,
    createdAt: '2026-05-08'
  },
  {
    id: 4,
    title: '压力大的时候怎么放松',
    category: '压力管理',
    status: 1,
    readCount: 168,
    createdAt: '2026-05-06'
  },
  {
    id: 5,
    title: '如何建立积极心态',
    category: '心理科普',
    status: 0,
    readCount: 66,
    createdAt: '2026-05-01'
  },
  {
    id: 6,
    title: '长期失眠的心理原因',
    category: '睡眠健康',
    status: 1,
    readCount: 99,
    createdAt: '2026-04-28'
  }
]

function mockArticlePage(params) {
  return new Promise((resolve) => {
    setTimeout(() => {
      let list = [...mockList]

      if (params.title) {
        list = list.filter((item) => item.title.includes(params.title))
      }

      if (params.status !== '' && params.status !== undefined) {
        list = list.filter((item) => item.status === params.status)
      }

      const start = (params.pageNum - 1) * params.pageSize
      const end = start + params.pageSize
      const records = list.slice(start, end)

      resolve({
        records,
        total: list.length
      })
    }, 300)
  })
}
</script>

<style lang="scss" scoped>

</style>