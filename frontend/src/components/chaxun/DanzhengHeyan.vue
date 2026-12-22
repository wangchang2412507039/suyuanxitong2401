<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header><span class="sy-mokuaibiaoti">单证防伪验真（指纹比对）</span></template>

    <div class="heyan-biaodan">
      <el-input v-model="suyuanMa" placeholder="溯源码（可选，用于缩小范围）" style="max-width:320px" />
      <el-upload class="shangchuan-qu" drag :auto-upload="false" :limit="1" accept=".pdf,.jpg,.jpeg,.png,.doc,.docx" @change="xuanzeWenjian">
        <el-icon class="el-icon--upload"><UploadFilled /></el-icon>
        <div class="el-upload__text">拖拽待验真文件到此处，或<em>点击选择</em></div>
      </el-upload>
      <el-button type="primary" :loading="heyanZhong" :disabled="!dangqianWenjian" @click="heyan">开始验真</el-button>
    </div>

    <el-alert
      v-if="jieguo"
      :title="jieguo.xiaoxi"
      :type="jieguo.heyanTongguo ? 'success' : 'error'"
      show-icon
      :closable="false"
      class="sy-jianju-shang"
    />
    <div v-if="jieguo" class="heyan-xiangqing">
      <div><span class="biaoqian">上传文件</span><span class="zhi">{{ jieguo.shangchuanWenjianming }}</span></div>
      <div><span class="biaoqian">文件指纹</span><span class="zhi sy-dengkuan">{{ syDuanHaxi(jieguo.shangchuanHash, 16, 12) }}</span></div>
      <div><span class="biaoqian">验真状态</span><span class="zhi">{{ jieguo.zhuangtai }}</span></div>
    </div>
  </el-card>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { UploadFilled } from '@element-plus/icons-vue';
import { heyanDanzhengWenjian } from '../../api/danzhengApi.js';
import { syDuanHaxi } from '../../gongju/syGeshihua.js';

const suyuanMa = ref('');
const dangqianWenjian = ref(null);
const heyanZhong = ref(false);
const jieguo = ref(null);

function xuanzeWenjian(file) { dangqianWenjian.value = file.raw || file; }

async function heyan() {
  if (!dangqianWenjian.value) return;
  heyanZhong.value = true;
  try {
    jieguo.value = await heyanDanzhengWenjian(dangqianWenjian.value, suyuanMa.value);
  } catch (err) { ElMessage.error(err.message); }
  finally { heyanZhong.value = false; }
}
</script>

<style scoped>
.heyan-biaodan { display: flex; flex-direction: column; gap: 12px; align-items: flex-start; }
.shangchuan-qu { width: 100%; max-width: 480px; }
.heyan-xiangqing { display: flex; flex-direction: column; gap: 8px; margin-top: 16px; font-size: 13px; }
.biaoqian { color: var(--sy-cizi); margin-right: 8px; }
.zhi { color: var(--sy-zhuzi); }
</style>
