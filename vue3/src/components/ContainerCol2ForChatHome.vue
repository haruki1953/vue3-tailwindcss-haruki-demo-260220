<script setup lang="ts">
import { useWindowSize } from '@vueuse/core'
import type { ElScrollbar } from 'element-plus'

const { width: windowWidth } = useWindowSize()

const refElScrollbar = ref<null | InstanceType<typeof ElScrollbar>>(null)

defineExpose({
  refElScrollbar,
})
</script>

<template>
  <div class="container-col2">
    <div class="flex justify-center">
      <!-- 边距占位 展开时显示（即左栏存在时） -->
      <div v-show="true" class="w-[40px]"></div>
      <!-- 左栏 -->
      <div
        v-show="true"
        :style="{
          width: `${500 + 10}px`,
        }"
      >
        <div class="slot-col2-with-el-scrollbar sticky top-0 h-dvh">
          <ElScrollbar ref="refElScrollbar" height="100dvh">
            <div class="slot-col2 mr-[10px]">
              <slot name="col2"></slot>
            </div>
          </ElScrollbar>
        </div>
      </div>
      <!-- 收起按钮与拖拽线，展开时显示（即左栏存在时） -->
      <div v-show="true" class="w-[29px]">
        <div class="sticky top-0 h-dvh">
          <div
            class="col-collapse-button-and-drag-line flex h-full cursor-col-resize items-stretch"
            :class="{
              'is-dragging': false,
            }"
          >
            <!-- 占位空白 -->
            <div class="flex-1"></div>
            <!-- 拖拽线 -->
            <div class="flow-root">
              <div
                class="h-full border-l-[3px] border-el-primary transition-opacity"
              ></div>
            </div>
            <!-- 收起按钮 -->
            <div class="w-[18px]">
              <div class="flex h-full items-center">
                <div
                  class="h-[100px] cursor-pointer rounded-r-[16px] bg-el-primary"
                >
                  <div class="flex h-full items-center">
                    <div class="text-white">
                      <RiArrowLeftWideFill size="100%"></RiArrowLeftWideFill>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <!-- 展开按钮与边距占位，收起时显示（即左栏不存在时） -->
      <div v-show="false" class="w-[40px]">
        <div class="sticky top-0 h-dvh">
          <div
            class="col-expand-button-and-margin-placeholder flex h-full cursor-default items-stretch"
            :class="{
              'is-dragging': false,
            }"
          >
            <!-- 展开按钮 -->
            <div class="w-[18px]">
              <div class="flex h-full items-center">
                <div
                  class="h-[100px] cursor-pointer rounded-r-[16px] bg-el-primary"
                >
                  <div class="flex h-full items-center">
                    <div class="text-white">
                      <RiArrowRightWideFill size="100%"></RiArrowRightWideFill>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <!-- 占位空白 -->
            <div class="flex-1"></div>
          </div>
        </div>
      </div>
      <!-- 右栏 -->
      <div class="flex-1 overflow-hidden">
        <div
          class="slot-col1"
          :class="{
            // 左栏不显示时为true，左栏显示时为false
            'mx-auto max-w-[768px]': false,
          }"
        >
          <slot name="col1"></slot>
        </div>
      </div>
      <!-- 边距占位 -->
      <div class="w-[40px]"></div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.container-col2 {
  :deep() {
    .slot-col2-with-el-scrollbar {
      .el-scrollbar__wrap {
        // 防止目标区域中的滚动触发父元素中的滚动
        overscroll-behavior: contain;
      }
    }
  }
}

.col-collapse-button-and-drag-line {
  transition-property: opacity;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 500ms;
  transition-delay: 200ms;

  opacity: 0;

  &:hover,
  &.is-dragging {
    opacity: 1;
  }
}

.col-expand-button-and-margin-placeholder {
  transition-property: opacity;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;

  opacity: 0.6;

  &:hover,
  &.is-dragging {
    opacity: 1;
  }
}
</style>
