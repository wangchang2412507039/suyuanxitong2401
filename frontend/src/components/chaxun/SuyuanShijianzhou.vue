<template>
  <el-card class="sy-kapian" shadow="never">
    <template #header><span class="sy-mokuaibiaoti">跨境流转时间轴查询</span></template>

    <div class="chaxun-hang">
      <el-input v-model="suyuanMa" placeholder="输入溯源码，如 FTP-2026-0001" style="max-width:360px" @keyup.enter="chaxun" />
      <el-button type="primary" :loading="chaxunZhong" @click="chaxun">查询溯源</el-button>
    </div>

    <template v-if="jieguo">
      <el-divider />
      <div class="shangpin-xinxi">
        <div><span class="biaoqian">商品名称</span><span class="zhi">{{ jieguo.shangpinXinxi?.shangpinMingcheng || '-' }}</span></div>
        <div><span class="biaoqian">溯源码</span><span class="zhi">{{ jieguo.suyuanMa }}</span></div>
        <div><span class="biaoqian">链状态</span><span class="zhi">{{ jieguo.lianZhuangtai?.lianYouxiao ? '校验通过' : '校验异常' }}</span></div>
      </div>

      <el-timeline class="sy-jianju-shang">
        <el-timeline-item
          v-for="(ji, idx) in jieguo.shijianzhou"
          :key="idx"
          :timestamp="geshihuaShijian(ji.shijianchuo)"
          :color="ji.qianmingYouxiao === true ? '#28cd41' : '#ff9500'"
          placement="top"
        >
          <div class="shijian-xiang">
            <div class="shijian-tou">
              <strong>{{ ji.huanjieMingcheng || ji.huanjie }}</strong>
              <el-tag size="small" :type="ji.qianmingYouxiao === true ? 'success' : 'warning'">
                {{ ji.qianmingYouxiao === true ? '签名有效' : '无签名/旧块' }}
              </el-tag>
            </div>
            <div class="shijian-ming">{{ ji.jueseMingcheng || ji.caozuoJuese }} · {{ ji.didian }}</div>
            <div class="shijian-haxi sy-dengkuan">区块 #{{ ji.qukuaiSuoyin }} · {{ syDuanHaxi(ji.qukuaiHash, 12, 8) }}</div>
            <div v-if="ji.danzhengMingcheng" class="shijian-ming">单证：{{ ji.danzhengMingcheng }}</div>
          </div>
        </el-timeline-item>
      </el-timeline>
    </template>
  </el-card>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { chaxunSuyuanShijianzhou } from '../../api/suyuanApi.js';
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

const suyuanMa = ref('');
const chaxunZhong = ref(false);
const jieguo = ref(null);

function geshihuaShijian(v) { return syGeshihuaShijian(v); }

async function chaxun() {
  if (!suyuanMa.value.trim()) { ElMessage.warning('请输入溯源码'); return; }
  chaxunZhong.value = true;
  try {
    jieguo.value = await chaxunSuyuanShijianzhou(suyuanMa.value);
  } catch (err) { ElMessage.error(err.message); jieguo.value = null; }
  finally { chaxunZhong.value = false; }
}
</script>

<style scoped>
.chaxun-hang { display: flex; gap: 12px; }
.shangpin-xinxi { display: flex; flex-wrap: wrap; gap: 24px; }
.shangpin-xinxi > div { font-size: 13px; }
.biaoqian { color: var(--sy-cizi); margin-right: 8px; }
.zhi { color: var(--sy-zhuzi); font-weight: 500; }
.shijian-tou { display: flex; align-items: center; gap: 10px; }
.shijian-ming { font-size: 13px; color: var(--sy-cizi); margin-top: 4px; }
.shijian-haxi { font-size: 12px; color: #007aff; margin-top: 4px; }
</style>
