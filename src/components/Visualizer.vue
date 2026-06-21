<script setup lang="ts">
import { ref } from "vue";

const props = defineProps<{
  analyzer: AnalyserNode;
  dataArray: Uint8Array;
}>();

const voiceCanvas = ref<HTMLCanvasElement>();

const draw = () => {
  const { analyzer, dataArray } = props;
  analyzer.getByteFrequencyData(dataArray as Uint8Array<ArrayBuffer>);

  if (!voiceCanvas.value) return;
  const { width, height } = voiceCanvas.value;
  const ctx = voiceCanvas.value.getContext("2d") as CanvasRenderingContext2D;
  if (!ctx) return;
  ctx.clearRect(0, 0, width, height);

  const step = 3;

  const barWidth = width / (dataArray.length / step);

  ctx.fillStyle = "black";
  for (let i = 0; i < dataArray.length; i += step) {
    // dataArray[i];
    ctx.fillRect(i * barWidth, height - dataArray[i], barWidth, dataArray[i]);
  }

  requestAnimationFrame(draw);
};
requestAnimationFrame(draw);
</script>

<template>
  <div>
    <canvas ref="voiceCanvas" width="1000" height="400"></canvas>
  </div>
</template>
