<template>
  <div 
    class="signal-particles-container" 
    :style="containerStyle"
  >
    <canvas ref="canvasRef" class="particle-canvas" />
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, computed } from 'vue';

const props = defineProps({
  mode: {
    type: String,
    default: 'dark'
  },
  speed: {
    type: Number,
    default: 1.0
  },
  radius: {
    type: Number,
    default: 2
  },
  spacing: {
    type: Number,
    default: 20
  },
  hue: {
    type: Number,
    default: 0
  },
  saturation: {
    type: Number,
    default: 1.0
  },
  brightness: {
    type: Number,
    default: 1.0
  }
});

const canvasRef = ref(null);
let animationFrameId = null;
let time = 0;
let isVisible = true;

const containerStyle = computed(() => {
  const filters = [];
  if (props.hue !== 0) filters.push(`hue-rotate(${props.hue}deg)`);
  if (props.saturation !== 1) filters.push(`saturate(${props.saturation})`);
  if (props.brightness !== 1) filters.push(`brightness(${props.brightness})`);
  
  return {
    filter: filters.length > 0 ? filters.join(' ') : 'none'
  };
});

onMounted(() => {
  const canvas = canvasRef.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d', { alpha: true });
  if (!ctx) return;

  let width = 0;
  let height = 0;

  const resize = () => {
    const dpr = Math.max(window.devicePixelRatio || 1, 2);
    const rect = canvas.getBoundingClientRect();
    width = rect.width;
    height = rect.height;
    canvas.width = Math.round(width * dpr);
    canvas.height = Math.round(height * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.imageSmoothingEnabled = true;
    ctx.imageSmoothingQuality = 'high';
  };

  const draw = () => {
    if (!isVisible) {
      animationFrameId = 0;
      return;
    }

    ctx.clearRect(0, 0, width, height);

    const spacing = props.spacing;
    const dotRadius = props.radius;

    const cols = Math.floor(width / spacing);
    const rows = Math.floor(height / spacing);
    const offsetX = (width - cols * spacing) / 2;
    const offsetY = (height - rows * spacing) / 2;

    const isLight = props.mode === 'light';

    for (let i = 0; i <= cols; i++) {
      for (let j = 0; j <= rows; j++) {
        const x = offsetX + i * spacing;
        const y = offsetY + j * spacing;

        const nx = i * 0.1;
        const ny = j * 0.1;

        const wave1 = Math.sin(nx + time * 0.5) * Math.cos(ny - time * 0.3);
        const wave2 = Math.sin(nx * 0.5 - ny * 0.5 + time * 0.8);
        const value = wave1 + wave2;

        if (value > 0.1) {
          ctx.beginPath();
          ctx.arc(x, y, dotRadius, 0, Math.PI * 2, false);

          const highlightCheck = Math.sin(i * 12.34) * Math.cos(j * 56.78);

          if (highlightCheck > 0.98) {
            ctx.fillStyle = isLight ? 'rgba(37, 99, 235, 0.4)' : '#3b82f6'; // 蓝色高亮信号
          } else if (highlightCheck < -0.98) {
            ctx.fillStyle = isLight ? 'rgba(124, 58, 237, 0.4)' : '#8b5cf6'; // 紫色高亮信号
          } else {
            if (isLight) {
              const alpha = Math.min(0.22, (value - 0.1) * 0.3);
              ctx.fillStyle = `rgba(100, 116, 139, ${alpha})`;
            } else {
              const alpha = Math.min(0.65, (value - 0.1) * 0.85);
              ctx.fillStyle = `rgba(148, 163, 184, ${alpha})`;
            }
          }

          ctx.fill();
        }
      }
    }

    time += 0.02 * props.speed;
    animationFrameId = requestAnimationFrame(draw);
  };

  const handleVisibilityChange = () => {
    if (document.hidden) {
      isVisible = false;
      if (animationFrameId) {
        cancelAnimationFrame(animationFrameId);
        animationFrameId = 0;
      }
    } else {
      isVisible = true;
      if (!animationFrameId) {
        animationFrameId = requestAnimationFrame(draw);
      }
    }
  };

  const resizeObserver = new ResizeObserver(() => {
    resize();
  });

  resizeObserver.observe(canvas);
  document.addEventListener('visibilitychange', handleVisibilityChange);
  
  resize();
  animationFrameId = requestAnimationFrame(draw);

  onBeforeUnmount(() => {
    if (animationFrameId) {
      cancelAnimationFrame(animationFrameId);
    }
    resizeObserver.disconnect();
    document.removeEventListener('visibilitychange', handleVisibilityChange);
  });
});
</script>

<style scoped>
.signal-particles-container {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
}

.particle-canvas {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
