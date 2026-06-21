<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{
  shareAnalyzer: [AnalyserNode];
}>();

const audioFile = ref<File | null>(null);

let sourceNode: AudioBufferSourceNode;
const audioCtx = new AudioContext();
const getAudioFile = async (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (!target.files || target.files.length == 0) return;
  audioFile.value = target.files[0];

  if (sourceNode) sourceNode.stop(0);
  const buffer = await audioFile.value.arrayBuffer();
  const decodedBuffer = await audioCtx.decodeAudioData(buffer);
  sourceNode = new AudioBufferSourceNode(audioCtx);
  sourceNode.buffer = decodedBuffer;
  const analyzer = new AnalyserNode(audioCtx);
  sourceNode.connect(analyzer);
  analyzer.connect(audioCtx.destination);
  sourceNode.start(0);

  emit("shareAnalyzer", analyzer);

  if (audioCtx.state === "suspended") {
    audioCtx.resume();
  }
};
</script>

<template>
  <div>
    <input type="file" accept="audio/*" @change="getAudioFile" />
  </div>
</template>
