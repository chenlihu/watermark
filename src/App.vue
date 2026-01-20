<script setup>
import WatermarkEditor from './components/WatermarkEditor.vue'
</script>

<template>
  <el-config-provider>
    <WatermarkEditor />
  </el-config-provider>
</template>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  height: 100vh;
  overflow: hidden;
}
#app {
  height: 100%;
  width: 100%;
}
</style>
