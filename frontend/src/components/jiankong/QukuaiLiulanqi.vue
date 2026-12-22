<template>
  <el-card class="sy-kapian sy-jianju-shang sy-kapian-man" shadow="never">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">区块链账本浏览</span>
        <span class="laiyuan">数据来源：{{ laiyuanMingcheng || '-' }}</span>
      </div>
    </template>

    <div v-if="jiazaiZhong" class="zhuangtai">正在加载账本...</div>
    <div v-else-if="qukuaiLiebiao.length === 0" class="zhuangtai">暂无区块数据</div>
    <div v-else class="qukuai-liebiao">
      <div v-for="qukuai in qukuaiLiebiao" :key="qukuai.index" class="qukuai-xiang">
        <div class="qukuai-tou">
          <span class="suoyin">区块 #{{ qukuai.index }}</span>
          <span class="shijian">{{ geshihuaShijian(qukuai.timestamp) }}</span>
        </div>
        <div class="qukuai-neirong">
          <div class="hang"><span class="biaoqian">哈希</span><span class="zhi sy-dengkuan">{{ syDuanHaxi(qukuai.hash, 16, 12) }}</span></div>
          <div class="hang"><span class="biaoqian">前哈希</span><span class="zhi sy-dengkuan">{{ syDuanHaxi(qukuai.previousHash, 16, 12) }}</span></div>
          <div class="hang"><span class="biaoqian">数据</span><span class="zhi">{{ geshihuaShuju(qukuai.data) }}</span></div>
          <div class="hang"><span class="biaoqian">nonce</span><span class="zhi sy-shuzidenkuan">{{ qukuai.nonce }}</span></div>
        </div>
      </div>
    </div>
  </el-card>
</template>

<script setup>
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihua.js';

defineProps({
  qukuaiLiebiao: { type: Array, default: () => [] },
  laiyuanMingcheng: { type: String, default: '' },
  lianYouxiao: { type: Boolean, default: true },
  jiazaiZhong: { type: Boolean, default: false },
});

function geshihuaShijian(shijianchuo) {
  return syGeshihuaShijian(shijianchuo);
}

function geshihuaShuju(data) {
  if (data && typeof data === 'object') {
    return data.suyuanMa ? `${data.suyuanMa} · ${data.huanjie || ''}` : JSON.stringify(data);
  }
  return String(data ?? '-');
}
</script>

<style scoped>
.laiyuan { font-size: 12px; color: var(--sy-cizi); }
.zhuangtai { padding: 32px; text-align: center; color: var(--sy-cizi); }
.qukuai-liebiao { display: flex; flex-direction: column; gap: 10px; }
.qukuai-xiang { border: 1px solid var(--sy-kapian-biankuang); border-radius: 10px; padding: 12px 14px; background: rgba(255,255,255,0.6); }
.qukuai-tou { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
.suoyin { font-weight: 600; color: #007aff; }
.shijian { font-size: 12px; color: var(--sy-cizi); }
.qukuai-neirong { display: flex; flex-direction: column; gap: 4px; }
.hang { display: flex; gap: 10px; font-size: 12.5px; }
.biaoqian { width: 56px; color: var(--sy-cizi); flex-shrink: 0; }
.zhi { color: var(--sy-zhuzi); word-break: break-all; }
</style>
