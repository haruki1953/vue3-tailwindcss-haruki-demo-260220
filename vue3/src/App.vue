<script setup lang="ts">
import { useDark } from '@vueuse/core'

useDark()
</script>

<template>
  <div>
    <!-- 主滚动条 -->
    <ElScrollbar height="100dvh" class="appMainElScrollbar">
      <RouterView></RouterView>
    </ElScrollbar>
  </div>
</template>

<style scoped lang="scss"></style>
