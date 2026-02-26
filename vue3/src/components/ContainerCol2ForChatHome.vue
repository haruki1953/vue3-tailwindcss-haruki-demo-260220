<script setup lang="ts">
import { useWindowSize } from '@vueuse/core'
import type { ElScrollbar } from 'element-plus'

const { width: windowWidth } = useWindowSize()

// ---------------------------
// 状态（未来可持久化）
// ---------------------------
const isExpanded = ref(true) // 左栏是否展开
const rawWidth = ref(400) // 用户拖拽得到的原始宽度（未限制）
// 新增一个分档可调节的，主要用于，控制最大宽度，也像别的值一样右set之类的便于未来弄store
// 2000 1800 1600 1400 1200(默认) 1000
const contentMaxWidthPresetTuple = [2000, 1800, 1600, 1400, 1200, 1000] as const
type contentMaxWidthPresetType = (typeof contentMaxWidthPresetTuple)[number]
const contentMaxWidthPreset = ref<contentMaxWidthPresetType>(1200)

const isExpandedSet = (val: boolean) => {
  isExpanded.value = val
}
const isExpandedVal = computed(() => isExpanded.value)

const rawWidthSet = (val: number) => {
  rawWidth.value = val
}
const rawWidthVal = computed(() => rawWidth.value)

const contentMaxWidthPresetSet = (val: contentMaxWidthPresetType) => {
  contentMaxWidthPreset.value = val
}
const contentMaxWidthPresetVal = computed(() => contentMaxWidthPreset.value)

// 对于 contentMaxWidthPreset，还有几个东西
// contentMaxWidthPresetCanIncrease 计算属性，当前是否能增大
// contentMaxWidthPresetCanDecrease 计算属性，当前是否能减小
// contentMaxWidthPresetIncrease 方法，增大contentMaxWidthPreset
// contentMaxWidthPresetDecrease 方法，减小contentMaxWidthPreset
// 注意是否能增大减小或设置操作，不是单纯的根据现值减小
// 是智能的判断windowWidth值来弄的

// ---------------------------
// contentMaxWidthPreset 相关
// ---------------------------

// 内部工具：基于 current + windowWidth 找“下一档可用 preset”

const findContentMaxWidthPresetNextLargerWithinWindow = (
  current: number,
  ww: number
): contentMaxWidthPresetType | null => {
  // windowWidth 不够大，增大没有意义
  if (current > ww) {
    return null
  }
  // tuple 是从大到小排的：[2000, 1800, 1600, 1400, 1200, 1000]
  for (const preset of [...contentMaxWidthPresetTuple].reverse()) {
    // “更大的一档”
    if (preset > current) {
      return preset
    }
  }
  return null
}

const findContentMaxWidthPresetNextSmallerWithinWindow = (
  current: number,
  ww: number
): contentMaxWidthPresetType | null => {
  // 同样利用从大到小的顺序：
  // 第一个满足 preset < current && preset <= ww 的，就是“下一档可用的更小值”
  for (const preset of contentMaxWidthPresetTuple) {
    if (preset < current && preset <= ww) {
      return preset
    }
  }
  return null
}

// 计算属性：当前是否能增大（智能考虑 windowWidth）
const contentMaxWidthPresetCanIncrease = computed(() => {
  const current = contentMaxWidthPresetVal.value
  const ww = windowWidth.value

  const next = findContentMaxWidthPresetNextLargerWithinWindow(current, ww)
  return next !== null
})

// 计算属性：当前是否能减小（智能考虑 windowWidth）
const contentMaxWidthPresetCanDecrease = computed(() => {
  const current = contentMaxWidthPresetVal.value
  const ww = windowWidth.value

  const next = findContentMaxWidthPresetNextSmallerWithinWindow(current, ww)
  return next !== null
})

// 方法：增大 contentMaxWidthPreset（智能跳档）
const contentMaxWidthPresetIncrease = () => {
  const current = contentMaxWidthPresetVal.value
  const ww = windowWidth.value

  const next = findContentMaxWidthPresetNextLargerWithinWindow(current, ww)
  if (next === null) return

  contentMaxWidthPresetSet(next)
}

// 方法：减小 contentMaxWidthPreset（智能跳档）
const contentMaxWidthPresetDecrease = () => {
  const current = contentMaxWidthPresetVal.value
  const ww = windowWidth.value

  const next = findContentMaxWidthPresetNextSmallerWithinWindow(current, ww)
  if (next === null) return

  contentMaxWidthPresetSet(next)
}

// 还得改，不光是否能增减是需要判断windowWidth，实际增减操作时也需智能根据windowWidth
// 你是不是判断是否需减小时，就没判断windowWidth，如果窗口小于最小的的话再减小也没意义
// 实际增减操作时也需智能根据windowWidth，也是必要的体验
// 你没有理解我，实际增减操作时也需智能根据windowWidth，不只是需要再次判断，需要根据windowWidth智能跳档，而不只是纯纯只增减一档
// 还有 tuple.indexOf(current) 这个绝对不要用，应该根据current的数字大小去数组里比较更稳妥，contentMaxWidthPreset.value可能非标准数字要绝对鲁棒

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
const FIXED_DRAG_AND_BUTTON = 22
const FIXED_RIGHT_MARGIN = 32

const FIXED_TOTAL =
  FIXED_LEFT_MARGIN + LEFT_EXTRA + FIXED_DRAG_AND_BUTTON + FIXED_RIGHT_MARGIN
// = 32 + 10 + 18 + 32 = 92

const finalWidth = computed(() => {
  // 限制最大窗口宽度
  const total = Math.min(windowWidth.value, contentMaxWidthPresetVal.value)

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
  <div>
    <div
      class="mx-auto"
      :style="{
        maxWidth: `${contentMaxWidthPresetVal}px`,
      }"
    >
      <div class="container-col2">
        <div class="flex justify-center">
          <!-- 边距占位 -->
          <div :style="{ width: `${FIXED_LEFT_MARGIN}px` }"></div>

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
              <div class="flex h-full items-stretch">
                <!-- 拖拽线这一块 -->
                <div class="w-[18px]">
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
                            <div
                              class="h-full border-l-[3px] border-el-primary"
                            ></div>
                          </div>
                        </div>
                      </div>
                      <!-- 收起按钮 -->
                      <div class="absolute inset-0">
                        <div class="flex h-full items-center justify-center">
                          <div
                            class="h-[128px] cursor-default rounded-[8px] bg-el-primary"
                            @pointerdown.stop
                          >
                            <div class="flex h-full flex-col items-stretch">
                              <!-- 最大宽度增大按钮 -->
                              <template v-if="contentMaxWidthPresetCanIncrease">
                                <div
                                  class="cursor-pointer"
                                  @click="contentMaxWidthPresetIncrease"
                                >
                                  <div
                                    class="mb-[4px] mt-[5px] flex justify-center text-white"
                                  >
                                    <RiAddFill size="80%"></RiAddFill>
                                  </div>
                                </div>
                                <div
                                  class="border-t-[2px] border-color-background"
                                ></div>
                              </template>
                              <!-- 收起按钮 -->
                              <div
                                class="flex-1 cursor-pointer"
                                @click.stop="collapse"
                              >
                                <div class="flex h-full items-center">
                                  <div class="text-white">
                                    <RiArrowLeftWideFill
                                      size="100%"
                                    ></RiArrowLeftWideFill>
                                  </div>
                                </div>
                              </div>
                              <!-- 最大宽度减小按钮 -->
                              <template v-if="contentMaxWidthPresetCanDecrease">
                                <div
                                  class="border-t-[2px] border-color-background"
                                ></div>
                                <div
                                  class="cursor-pointer"
                                  @click="contentMaxWidthPresetDecrease"
                                >
                                  <div
                                    class="mb-[5px] mt-[4px] flex justify-center text-white"
                                  >
                                    <RiSubtractFill size="80%"></RiSubtractFill>
                                  </div>
                                </div>
                              </template>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <!-- 占位 -->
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

        <!-- 展开按钮，固定定位 -->
        <div v-show="!isExpandedVal" class="fixed bottom-0 left-0 top-0">
          <div class="h-full w-[18px]">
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
        </div>
      </div>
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
  transition-duration: 300ms;
  // transition-delay: 200ms;

  opacity: 0;

  &:hover,
  &.is-dragging {
    opacity: 1;
  }
}
</style>
