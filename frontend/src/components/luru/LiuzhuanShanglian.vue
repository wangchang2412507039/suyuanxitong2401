<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header><span class="sy-mokuaibiaoti">提交跨境流转事件（角色签名上链）</span></template>

    <el-form :model="biaodan" label-width="110px" class="shanglian-biaodan">
      <el-form-item label="溯源码">
        <el-input v-model="biaodan.suyuanMa" placeholder="如 FTP-2026-0001" />
      </el-form-item>
      <el-form-item label="操作角色">
        <el-select v-model="biaodan.caozuoJuese" placeholder="请选择角色" style="width:100%">
          <el-option v-for="j in jueseXuanxiangLiebiao" :key="j.juese" :label="j.mingcheng" :value="j.juese" />
        </el-select>
      </el-form-item>
      <el-form-item label="流转环节">
        <el-select v-model="biaodan.huanjie" placeholder="请选择环节" style="width:100%">
          <el-option v-for="(ming, biao) in huanjieMingchengZidian" :key="biao" :label="ming" :value="biao" />
        </el-select>
      </el-form-item>
      <el-form-item label="操作地点"><el-input v-model="biaodan.didian" /></el-form-item>
      <el-form-item label="备注"><el-input v-model="biaodan.beizhu" type="textarea" :rows="2" /></el-form-item>
      <el-form-item>
        <el-button type="primary" :loading="tijiaoZhong" @click="tijiao">签名并上链</el-button>
      </el-form-item>
    </el-form>

    <el-alert v-if="jieguo" :title="jieguo.xiaoxi || '上链成功'" type="success" show-icon :closable="false" class="sy-jianju-shang" />
  </el-card>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { tijiaoSuyuanShijian } from '../../api/suyuanApi.js';
import { huanjieMingchengZidian, jueseXuanxiangLiebiao } from '../../peizhi/jueseZidian.js';

const biaodan = ref({ suyuanMa: '', caozuoJuese: '', huanjie: '', didian: '', beizhu: '' });
const tijiaoZhong = ref(false);
const jieguo = ref(null);

async function tijiao() {
  const b = biaodan.value;
  if (!b.suyuanMa || !b.caozuoJuese || !b.huanjie || !b.didian) {
    ElMessage.warning('溯源码、角色、环节、地点均为必填项');
    return;
  }
  tijiaoZhong.value = true;
  try {
    jieguo.value = await tijiaoSuyuanShijian(b);
    ElMessage.success('流转事件已上链');
  } catch (err) { ElMessage.error(err.message); }
  finally { tijiaoZhong.value = false; }
}
</script>

<style scoped>
.shanglian-biaodan { max-width: 560px; }
</style>
