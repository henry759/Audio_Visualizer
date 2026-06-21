<script setup lang="ts">
import { ref } from "vue";
import Analyzer from "./components/Analyzer.vue";
import Visualizer from "./components/Visualizer.vue";

const analyzerRef = ref<AnalyserNode>();
const dataArrayRef = ref<Uint8Array>();

const shareWithVisualizer = (analyzer: AnalyserNode) => {
  dataArrayRef.value = new Uint8Array(analyzer.frequencyBinCount);
  analyzerRef.value = analyzer;
};
</script>

<template>
  <div>
    <Analyzer @shareAnalyzer="shareWithVisualizer" />
    <Visualizer
      v-if="analyzerRef && dataArrayRef && dataArrayRef.length > 0"
      :analyzer="analyzerRef"
      :dataArray="dataArrayRef"
    />
  </div>
</template>
