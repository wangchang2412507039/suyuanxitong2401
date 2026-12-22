<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">新建商品批次档案</span>
        <el-button size="small" @click="jiazaiShangpin">刷新列表</el-button>
      </div>
    </template>

    <el-form :model="biaodan" label-width="110px" class="jiandang-biaodan">
      <el-form-item label="商品编码"><el-input v-model="biaodan.shangpinBianma" placeholder="如 SP-2026-0001" /></el-form-item>
      <el-form-item label="商品名称"><el-input v-model="biaodan.shangpinMingcheng" placeholder="如 澳洲进口成人奶粉" /></el-form-item>
      <el-form-item label="原产国"><el-input v-model="biaodan.yuanchandi" placeholder="澳大利亚" /></el-form-item>
      <el-form-item label="规格"><el-input v-model="biaodan.guige" placeholder="标准包装" /></el-form-item>
      <el-form-item label="溯源码"><el-input v-model="biaodan.suyuanMa" placeholder="留空自动生成 FTP-YYYY-0001" /></el-form-item>
      <el-form-item>
        <el-button type="primary" :loading="tijiaoZhong" @click="tijiao">建档</el-button>
      </el-form-item>
    </el-form>

    <el-divider />
    <div class="sy-mokuaitoubu sy-jianju-xia">
      <span class="sy-mokuaibiaoti">已建档商品</span>
      <span class="sy-fubiaoti">共 {{ shangpinLiebiao.length }} 条</span>
    </div>
    <el-table :data="shangpinLiebiao" class="sy-biaoge-man" size="small" empty-text="暂无商品档案">
      <el-table-column prop="suyuanMa" label="溯源码" min-width="150" />
      <el-table-column prop="shangpinBianma" label="商品编码" min-width="130" />
      <el-table-column prop="shangpinMingcheng" label="商品名称" min-width="160" />
      <el-table-column prop="yuanchandi" label="原产国" min-width="100" />
      <el-table-column prop="piciHao" label="批次号" min-width="150" />
    </el-table>
  </el-card>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { huoquShangpinLiebiao, chuangjianShangpinDangan } from '../../api/shangpinApi.js';

const biaodan = ref({ shangpinBianma: '', shangpinMingcheng: '', yuanchandi: '', guige: '', suyuanMa: '' });
const shangpinLiebiao = ref([]);
const tijiaoZhong = ref(false);

async function jiazaiShangpin() {
  try {
    const jieguo = await huoquShangpinLiebiao();
    shangpinLiebiao.value = jieguo.shuju || [];
  } catch (err) { ElMessage.error(err.message); }
}

async function tijiao() {
  if (!biaodan.value.shangpinBianma || !biaodan.value.shangpinMingcheng) {
    ElMessage.warning('商品编码和商品名称为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    const jieguo = await chuangjianShangpinDangan(biaodan.value);
    ElMessage.success(`建档成功，溯源码：${jieguo.shuju?.suyuanMa}`);
    biaodan.value = { shangpinBianma: '', shangpinMingcheng: '', yuanchandi: '', guige: '', suyuanMa: '' };
    await jiazaiShangpin();
  } catch (err) { ElMessage.error(err.message); }
  finally { tijiaoZhong.value = false; }
}

onMounted(jiazaiShangpin);
</script>

<style scoped>
.jiandang-biaodan { max-width: 560px; }
</style>
