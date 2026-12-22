<template>
  <div class="liuzhuanluru sy-yemian">
    <div class="sy-yemiantoubu">
      <h2 class="sy-yemianbiaoti">跨境流转与存证</h2>
      <p class="sy-fubiaoti">商品建档 · 带签名流转上链 · 电子单证存证</p>
    </div>

    <el-tabs v-model="activeTab" class="sy-jianju-shang">
      <el-tab-pane label="商品建档" name="jiandang">
        <ShangpinJiandang />
      </el-tab-pane>
      <el-tab-pane label="流转上链" name="shanglian">
        <LiuzhuanShanglian />
      </el-tab-pane>
      <el-tab-pane label="单证存证" name="danzheng">
        <DanzhengShangchuan />
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ShangpinJiandang from '../components/luru/ShangpinJiandang.vue';
import LiuzhuanShanglian from '../components/luru/LiuzhuanShanglian.vue';
import DanzhengShangchuan from '../components/luru/DanzhengShangchuan.vue';

const activeTab = ref('jiandang');
</script>
