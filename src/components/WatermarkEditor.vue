<script setup>
import { ref, reactive, onMounted, watch, nextTick } from 'vue'
import { UploadFilled } from '@element-plus/icons-vue'

// --- State ---
const imageUrl = ref(null)
const canvasRef = ref(null)
const containerRef = ref(null)

const config = reactive({
  text: '仅供参考',
  fontSize: 40,
  fontColor: '#000000',
  opacity: 0.3,
  rotate: -30,
  isTiled: 'tiled',
  gapX: 150,
  gapY: 150,
  x: 50, // Single mark X
  y: 50, // Single mark Y
})

// Original dimensions of the uploaded image
const originalSize = reactive({
  width: 0,
  height: 0
})

// --- Logic ---

const handleFileChange = (file) => {
  if (file.raw) {
    const reader = new FileReader()
    reader.onload = (e) => {
      imageUrl.value = e.target.result
      const img = new Image()
      img.onload = () => {
        originalSize.width = img.width
        originalSize.height = img.height
        drawWatermark()
      }
      img.src = e.target.result
    }
    reader.readAsDataURL(file.raw)
  }
}

const drawWatermark = () => {
  if (!imageUrl.value || !canvasRef.value) return
  
  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  
  // Set canvas size to original image size
  canvas.width = originalSize.width
  canvas.height = originalSize.height
  
  // 1. Draw Image
  const img = new Image()
  img.src = imageUrl.value
  img.onload = () => {
    ctx.clearRect(0, 0, canvas.width, canvas.height)
    ctx.drawImage(img, 0, 0)
    
    // 2. Draw Watermark
    ctx.save()
    ctx.font = `${config.fontSize}px sans-serif` // Changed to sans-serif
    ctx.fillStyle = hexToRgba(config.fontColor, config.opacity)
    ctx.textBaseline = 'middle'
    ctx.textAlign = 'center'
    
    if (config.isTiled === 'tiled') {
      drawTiled(ctx, canvas.width, canvas.height)
    } else {
      drawSingle(ctx)
    }
    ctx.restore()
  }
}

const drawSingle = (ctx) => {
  // Translate to position, rotate, draw
  const x = (originalSize.width * config.x) / 100
  const y = (originalSize.height * config.y) / 100
  
  ctx.translate(x, y)
  ctx.rotate((config.rotate * Math.PI) / 180)
  ctx.fillText(config.text, 0, 0)
}

const drawTiled = (ctx, width, height) => {
  // A simple grid tiling algorithm
  
  // Center of canvas
  const cx = width / 2
  const cy = height / 2
  
  ctx.translate(cx, cy)
  ctx.rotate((config.rotate * Math.PI) / 180)
  ctx.translate(-cx, -cy)

  // Use measureText to better estimate needed spacing if needed, but fixed gap is fine for now
  const textMsg = config.text || ' '
  const metrics = ctx.measureText(textMsg)
  const textWidth = metrics.width
  // We ensure min step is at least text width + some gap
  const stepX = config.gapX + textWidth + 20 
  const stepY = config.gapY + 50 // simplistic vertical step

  // Draw a grid that covers the rotated area. 
  const maxSize = Math.max(width, height) * 2
  const startX = -maxSize 
  const startY = -maxSize
  
  for (let x = startX; x < maxSize; x += stepX) {
     for (let y = startY; y < maxSize; y += stepY) {
        // Only draw if within reasonable bounds to save perf, though canvas clips automatically
        // Simple optimization: check distance to center? Not strictly necessary for this scale.
        ctx.fillText(textMsg, cx + x, cy + y)
     }
  }
}

const hexToRgba = (hex, opacity) => {
  let c;
  if(/^#([A-Fa-f0-9]{3}){1,2}$/.test(hex)){
      c= hex.substring(1).split('');
      if(c.length== 3){
          c= [c[0], c[0], c[1], c[1], c[2], c[2]];
      }
      c= '0x'+c.join('');
      return 'rgba('+[(c>>16)&255, (c>>8)&255, c&255].join(',')+','+opacity+')';
  }
  return `rgba(0,0,0,${opacity})`;
}

const downloadImage = () => {
  if (!canvasRef.value) return
  const link = document.createElement('a')
  link.download = 'watermarked_image.png'
  link.href = canvasRef.value.toDataURL('image/png')
  link.click()
}

watch(config, () => {
  drawWatermark()
})

</script>

<template>
  <el-container class="layout-container">
    <el-aside width="320px" class="sidebar">
      <div class="sidebar-header">
        <h2>Watermark Pro</h2>
      </div>
      
      <div class="controls">
        <el-upload
          class="upload-demo"
          action="#"
          :auto-upload="false"
          :show-file-list="false"
          :on-change="handleFileChange"
          accept="image/*"
        >
          <el-button type="primary" :icon="UploadFilled" class="full-width">选择图片</el-button>
        </el-upload>

        <el-divider content-position="left">水印设置</el-divider>
        
        <el-form :model="config" label-position="top" size="small">
          <el-form-item label="水印文字">
            <el-input v-model="config.text" />
          </el-form-item>
          
          <el-form-item label="模式">
             <el-radio-group v-model="config.isTiled">
              <el-radio-button label="tiled">平铺</el-radio-button>
              <el-radio-button label="single">单点</el-radio-button>
            </el-radio-group>
          </el-form-item>

          <el-row :gutter="10">
            <el-col :span="12">
               <el-form-item label="字体大小">
                <el-input-number v-model="config.fontSize" :min="10" :max="200" />
              </el-form-item>
            </el-col>
            <el-col :span="12">
               <el-form-item label="颜色">
                <el-color-picker v-model="config.fontColor" />
              </el-form-item>
            </el-col>
          </el-row>

          <el-form-item label="透明度">
            <el-slider v-model="config.opacity" :min="0.1" :max="1" :step="0.1" />
          </el-form-item>
          
          <el-form-item label="旋转角度">
            <el-slider v-model="config.rotate" :min="-180" :max="180" />
          </el-form-item>
          
          <template v-if="config.isTiled === 'tiled'">
            <el-form-item label="水平间距">
              <el-slider v-model="config.gapX" :min="0" :max="500" />
            </el-form-item>
            <el-form-item label="垂直间距">
              <el-slider v-model="config.gapY" :min="0" :max="500" />
            </el-form-item>
          </template>

          <template v-else>
             <el-form-item label="水平位置 (%)">
              <el-slider v-model="config.x" :min="0" :max="100" />
            </el-form-item>
             <el-form-item label="垂直位置 (%)">
              <el-slider v-model="config.y" :min="0" :max="100" />
            </el-form-item>
          </template>
        </el-form>

        <el-button type="success" class="full-width mt-4" @click="downloadImage" :disabled="!imageUrl">
          导出图片
        </el-button>
      </div>
    </el-aside>
    
    <el-main class="workspace">
      <div class="canvas-wrapper" ref="containerRef">
        <div v-if="!imageUrl" class="empty-state">
           <el-icon :size="60"><UploadFilled /></el-icon>
           <p>请在左侧上传图片</p>
        </div>
        <!-- Using CSS to fit the large canvas into view without changing its verification size -->
        <canvas ref="canvasRef" class="editor-canvas"></canvas>
      </div>
    </el-main>
  </el-container>
</template>

<style scoped>
.layout-container {
  height: 100vh;
  background-color: #f5f7fa;
}

.sidebar {
  background: white;
  border-right: 1px solid #e4e7ed;
  padding: 20px;
  display: flex;
  flex-direction: column;
}

.sidebar-header {
  margin-bottom: 20px;
}

.controls {
  flex: 1;
  overflow-y: auto;
}

.workspace {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background-color: #eef1f6;
  overflow: hidden;
  position: relative;
}

.canvas-wrapper {
  max-width: 100%;
  max-height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  background: white;
}

.editor-canvas {
  /* This is crucial: adjust max-width/max-height to viewport while finding aspect ratio. 
     Since we don't know the aspect ratio in CSS easily, we usually set max-width/height to 100% 
     and let object-fit equivalent logic handle it. 
     For canvas, setting 'max-width: 100%' and 'height: auto' generally works to scale it down visually. 
  */
  max-width: 100%;
  max-height: 90vh; /* Do not overflow height */
  height: auto; 
  display: block;
}

.full-width {
  width: 100%;
}

.mt-4 {
  margin-top: 20px;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #909399;
}
</style>