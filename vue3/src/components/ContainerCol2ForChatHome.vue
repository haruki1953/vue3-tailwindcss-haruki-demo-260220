<script setup lang="ts">
import { useEventListener, useWindowSize } from '@vueuse/core'
import type { ElScrollbar } from 'element-plus'

const { width: windowWidth } = useWindowSize()

// ---------------------------
// 状态（未来可持久化）
// ---------------------------
const isExpanded = ref(true) // 左栏是否展开
const rawWidth = ref(400) // 用户拖拽得到的原始宽度（未限制）
// 新增一个5档可调节的，主要用于，控制最大宽度，也像别的值一样右set之类的便于未来弄store
// 2000 1600 1400 1200(默认) 1000

const isExpandedSet = (val: boolean) => {
  isExpanded.value = val
}
const isExpandedVal = computed(() => isExpanded.value)

const rawWidthSet = (val: number) => {
  rawWidth.value = val
}
const rawWidthVal = computed(() => rawWidth.value)

// ---------------------------
// 拖拽状态
// ---------------------------
const dragging = ref(false)
const startX = ref(0)
const startWidth = ref(0)

// ---------------------------
// 限制逻辑（机制级正确）
// ---------------------------
const MIN_LEFT = 360
const MIN_RIGHT = 400

const FIXED_LEFT_MARGIN = 32
const LEFT_EXTRA = 10 // 左栏内部额外宽度
const FIXED_DRAG_AND_BUTTON = 18
const FIXED_RIGHT_MARGIN = 32

const FIXED_TOTAL =
  FIXED_LEFT_MARGIN + LEFT_EXTRA + FIXED_DRAG_AND_BUTTON + FIXED_RIGHT_MARGIN
// = 32 + 10 + 18 + 32 = 92

const MAX_WINDOW_WIDTH = 2000

const finalWidth = computed(() => {
  // 限制最大窗口宽度
  const total = Math.min(windowWidth.value, MAX_WINDOW_WIDTH)

  // 可用于左右栏分配的宽度
  const available = total - FIXED_TOTAL

  // 左栏最大宽度 = 可用宽度 - 右栏最小宽度
  const maxLeft = available - MIN_RIGHT

  return Math.min(Math.max(rawWidthVal.value, MIN_LEFT), maxLeft)
})

// ---------------------------
// 拖拽事件
// ---------------------------
const onDragStart = (e: PointerEvent) => {
  dragging.value = true
  startX.value = e.clientX
  startWidth.value = finalWidth.value

  window.addEventListener('pointermove', onDragMove)
  window.addEventListener('pointerup', onDragEnd)
}

const onDragMove = (e: PointerEvent) => {
  if (!dragging.value) return
  const delta = e.clientX - startX.value
  rawWidthSet(startWidth.value + delta)
}

const onDragEnd = () => {
  dragging.value = false
  window.removeEventListener('pointermove', onDragMove)
  window.removeEventListener('pointerup', onDragEnd)
}

// ---------------------------
// 展开/收起
// ---------------------------
const collapse = () => {
  isExpandedSet(false)
}

const expand = () => {
  isExpandedSet(true)
}

// ---------------------------
// ElScrollbar 引用
// ---------------------------
const refElScrollbar = ref<null | InstanceType<typeof ElScrollbar>>(null)

defineExpose({
  refElScrollbar,
})
</script>

<template>
  <!-- <div>
    <div
      class="mx-auto"
      :style="{
        maxWidth: `${1200}px`,
      }"
    > -->
  <div class="container-col2">
    <div class="flex justify-center">
      <!-- 边距占位（展开时显示） -->
      <div
        v-show="isExpandedVal"
        :style="{ width: `${FIXED_LEFT_MARGIN}px` }"
      ></div>

      <!-- 左栏 -->
      <div
        v-show="isExpandedVal"
        :style="{ width: `${finalWidth + LEFT_EXTRA}px` }"
      >
        <div class="slot-col2-with-el-scrollbar sticky top-0 h-dvh">
          <ElScrollbar ref="refElScrollbar" height="100dvh">
            <div class="slot-col2 mr-[10px]">
              <slot name="col2"></slot>
            </div>
          </ElScrollbar>
        </div>
      </div>

      <!-- 收起按钮 + 拖拽线（展开时显示） -->
      <div
        v-show="isExpandedVal"
        class="select-none"
        :style="{ width: `${FIXED_DRAG_AND_BUTTON}px` }"
      >
        <div class="sticky top-0 h-dvh">
          <div
            class="col-collapse-button-and-drag-line h-full cursor-col-resize"
            :class="{ 'is-dragging': dragging }"
            @pointerdown="onDragStart"
          >
            <div class="relative h-full">
              <!-- 拖拽线 -->
              <div class="absolute inset-0">
                <div class="flex h-full items-stretch justify-center">
                  <div class="flow-root">
                    <div class="h-full border-l-[3px] border-el-primary"></div>
                  </div>
                </div>
              </div>
              <!-- 收起按钮 -->
              <div class="absolute inset-0">
                <div class="flex h-full items-center justify-center">
                  <div
                    class="h-[100px] cursor-pointer rounded-full bg-el-primary"
                    @click.stop="collapse"
                    @pointerdown.stop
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
      </div>

      <!-- 展开按钮，同时作为占位边距（收起时显示） -->
      <div
        v-show="!isExpandedVal"
        :style="{ width: `${FIXED_RIGHT_MARGIN}px` }"
      >
        <div class="sticky top-0 h-dvh">
          <div class="flex h-full items-stretch">
            <!-- 展开按钮 -->
            <div class="w-[18px]">
              <div class="flex h-full items-center">
                <div
                  class="h-[100px] cursor-pointer rounded-r-[16px] bg-el-primary-light-4 transition-colors hover:bg-el-primary"
                  @click="expand"
                >
                  <div class="flex h-full items-center">
                    <div class="text-white">
                      <RiArrowRightWideFill size="100%"></RiArrowRightWideFill>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="flex-1"></div>
          </div>
        </div>
      </div>

      <!-- 右栏 -->
      <div class="flex-1 overflow-hidden">
        <div
          class="slot-col1"
          :class="{ 'mx-auto max-w-[768px]': !isExpandedVal }"
        >
          <slot name="col1"></slot>
        </div>
      </div>

      <!-- 边距占位 -->
      <div :style="{ width: `${FIXED_RIGHT_MARGIN}px` }"></div>
    </div>
  </div>
  <!-- </div>
  </div> -->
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
  transition-duration: 300ms;
  // transition-delay: 200ms;

  opacity: 0;

  &:hover,
  &.is-dragging {
    opacity: 1;
  }
}
</style>
