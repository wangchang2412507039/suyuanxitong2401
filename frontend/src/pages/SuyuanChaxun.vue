<template>
  <div class="suyuan-chaxun sy-yemian">
    <div class="sy-yemiantoubu">
      <h2 class="sy-yemianbiaoti">扫码溯源与验真</h2>
      <p class="sy-fubiaoti">按溯源码聚合跨境流转时间轴 · 单证指纹验真</p>
    </div>

    <el-tabs v-model="activeTab" class="sy-jianju-shang">
      <el-tab-pane label="溯源时间轴" name="shijianzhou">
        <SuyuanShijianzhou />
      </el-tab-pane>
      <el-tab-pane label="单证验真" name="heyan">
        <DanzhengHeyan />
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import SuyuanShijianzhou from '../components/chaxun/SuyuanShijianzhou.vue';
import DanzhengHeyan from '../components/chaxun/DanzhengHeyan.vue';

const activeTab = ref('shijianzhou');
</script>
