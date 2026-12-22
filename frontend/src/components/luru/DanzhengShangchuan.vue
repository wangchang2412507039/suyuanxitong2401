<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">电子单证存证（生成 SHA-256 指纹）</span>
        <el-button size="small" @click="jiazai">刷新列表</el-button>
      </div>
    </template>

    <el-upload
      class="shangchuan-qu"
      drag
      :auto-upload="false"
      :limit="1"
      accept=".pdf,.jpg,.jpeg,.png,.doc,.docx"
      @change="xuanzeWenjian"
    >
      <el-icon class="el-icon--upload"><UploadFilled /></el-icon>
      <div class="el-upload__text">拖拽文件到此处，或<em>点击选择</em>单证文件</div>
    </el-upload>
    <div class="caozuo-hang">
      <el-button type="primary" :loading="shangchuanZhong" :disabled="!dangqianWenjian" @click="shangchuan">上传存证</el-button>
      <span v-if="xinDanzheng" class="jieguo-wenben">指纹：{{ syDuanHaxi(xinDanzheng.danzhengHash, 16, 12) }}</span>
    </div>

    <el-divider />
    <div class="sy-mokuaibiaoti sy-jianju-xia">已存证单证</div>
    <el-table :data="danzhengLiebiao" size="small" empty-text="暂无单证" class="sy-biaoge-man">
      <el-table-column prop="danzhengBianhao" label="单证编号" min-width="150" />
      <el-table-column prop="danzhengMingcheng" label="文件名" min-width="160" />
      <el-table-column label="SHA-256" min-width="200">
        <template #default="scope"><span class="sy-dengkuan">{{ syDuanHaxi(scope.row.danzhengHash, 12, 8) }}</span></template>
      </el-table-column>
      <el-table-column label="大小" min-width="90">
        <template #default="scope">{{ syGeshihuaWenjianDaxiao(scope.row.wenjianDaxiao) }}</template>
      </el-table-column>
      <el-table-column label="操作" min-width="90">
        <template #default="scope">
          <el-link type="primary" :href="pinjieXiazaiDizhi(scope.row.danzhengBianhao)" target="_blank">下载</el-link>
        </template>
      </el-table-column>
    </el-table>
  </el-card>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { UploadFilled } from '@element-plus/icons-vue';
import { huoquDanzhengLiebiao, shangchuanDanzhengWenjian, pinjieXiazaiDizhi } from '../../api/danzhengApi.js';
import { syDuanHaxi, syGeshihuaWenjianDaxiao } from '../../gongju/syGeshihua.js';

const danzhengLiebiao = ref([]);
const dangqianWenjian = ref(null);
const shangchuanZhong = ref(false);
const xinDanzheng = ref(null);

async function jiazai() {
  try {
    const jieguo = await huoquDanzhengLiebiao();
    danzhengLiebiao.value = jieguo.shuju || [];
  } catch (err) { ElMessage.error(err.message); }
}

function xuanzeWenjian(file) {
  dangqianWenjian.value = file.raw || file;
}

async function shangchuan() {
  if (!dangqianWenjian.value) return;
  shangchuanZhong.value = true;
  try {
    const jieguo = await shangchuanDanzhengWenjian(dangqianWenjian.value);
    xinDanzheng.value = jieguo.shuju;
    ElMessage.success('单证存证成功');
    await jiazai();
  } catch (err) { ElMessage.error(err.message); }
  finally { shangchuanZhong.value = false; }
}

onMounted(jiazai);
</script>

<style scoped>
.shangchuan-qu { max-width: 480px; }
.caozuo-hang { display: flex; align-items: center; gap: 12px; margin-top: 12px; }
.jieguo-wenben { font-size: 12px; color: var(--sy-cizi); }
</style>
