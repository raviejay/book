<template>
  <div class="reader-container">
    <div class="reader-wrapper" ref="readerWrapper">
      <div class="image-stack">
        <div 
          class="image-panel" 
          v-for="(image, index) in images" 
          :key="index"
        >
          <img 
            :src="image.src" 
            :alt="image.alt"
            @dragstart.prevent
            loading="lazy"
          />
        </div>
      </div>
    </div>

    <!-- Reading progress indicator -->
    <div class="progress-bar">
      <div 
        class="progress-fill" 
        :style="{ height: `${scrollProgress}%` }"
      ></div>
    </div>

    <!-- Scroll to top button -->
    <button 
      class="scroll-top-btn" 
      v-show="showScrollTop"
      @click="scrollToTop"
    >
      ↑
    </button>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// Import your images from assets folder
import image1 from '@/assets/1.png'
import image2 from '@/assets/2.png'
import image3 from '@/assets/3.png'

const readerWrapper = ref(null)
const scrollProgress = ref(0)
const showScrollTop = ref(false)

// Your 3 images from assets folder
const images = reactive([
  {
    src: image1,
    alt: 'Page 1'
  },
  {
    src: image2,
    alt: 'Page 2'
  },
  {
    src: image3,
    alt: 'Page 3'
  }
])

// Handle scroll for progress and scroll-to-top button
const handleScroll = () => {
  const wrapper = readerWrapper.value
  if (wrapper) {
    const scrollTop = wrapper.scrollTop
    const scrollHeight = wrapper.scrollHeight - wrapper.clientHeight
    const progress = (scrollTop / scrollHeight) * 100
    
    scrollProgress.value = Math.min(100, Math.max(0, progress))
    showScrollTop.value = scrollTop > 200
  }
}

// Scroll to top function
const scrollToTop = () => {
  readerWrapper.value?.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

// Smooth scroll with mouse wheel
const handleWheel = (e) => {
  e.preventDefault()
  const wrapper = readerWrapper.value
  if (wrapper) {
    wrapper.scrollTop += e.deltaY * 0.5 // Smoother scrolling
  }
}

onMounted(() => {
  const wrapper = readerWrapper.value
  if (wrapper) {
    wrapper.addEventListener('scroll', handleScroll)
    wrapper.addEventListener('wheel', handleWheel, { passive: false })
  }
})

onUnmounted(() => {
  const wrapper = readerWrapper.value
  if (wrapper) {
    wrapper.removeEventListener('scroll', handleScroll)
    wrapper.removeEventListener('wheel', handleWheel)
  }
})
</script>

<style scoped>
.reader-container {
  position: relative;
  width: 100%;
  max-width: 600px;
  height: 100vh;
  margin: 0 auto;
  background: #1a1a1a;
  overflow: hidden;
}

.reader-wrapper {
  width: 100%;
  height: 100%;
  overflow-y: auto;
  overflow-x: hidden;
  scroll-behavior: smooth;
  
  /* Custom scrollbar */
  scrollbar-width: thin;
  scrollbar-color: #444 #1a1a1a;
}

.reader-wrapper::-webkit-scrollbar {
  width: 8px;
}

.reader-wrapper::-webkit-scrollbar-track {
  background: #1a1a1a;
}

.reader-wrapper::-webkit-scrollbar-thumb {
  background: #444;
  border-radius: 4px;
}

.reader-wrapper::-webkit-scrollbar-thumb:hover {
  background: #666;
}

.image-stack {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.image-panel {
  width: 100%;
  position: relative;
  background: #000;
}

.image-panel img {
  width: 100%;
  height: auto;
  display: block;
  user-select: none;
  object-fit: contain;
}

/* Progress bar */
.progress-bar {
  position: fixed;
  left: 0;
  top: 0;
  width: 4px;
  height: 100vh;
  background: rgba(255, 255, 255, 0.1);
  z-index: 100;
}

.progress-fill {
  width: 100%;
  background: linear-gradient(to bottom, #ff6b6b, #4ecdc4);
  transition: height 0.1s ease;
  border-radius: 0 0 2px 0;
}

/* Scroll to top button */
.scroll-top-btn {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
  z-index: 100;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.scroll-top-btn:hover {
  background: rgba(0, 0, 0, 0.9);
  border-color: rgba(255, 255, 255, 0.6);
  transform: scale(1.1);
}

/* Mobile responsive */
@media (max-width: 768px) {
  .reader-container {
    max-width: 100%;
  }
  
  .progress-bar {
    width: 3px;
  }
  
  .scroll-top-btn {
    bottom: 20px;
    right: 20px;
    width: 45px;
    height: 45px;
    font-size: 18px;
  }
}

/* Very small screens */
@media (max-width: 480px) {
  .reader-container {
    max-width: 400px;
  }
  
  .scroll-top-btn {
    bottom: 15px;
    right: 15px;
    width: 40px;
    height: 40px;
    font-size: 16px;
  }
}

/* Dark theme optimization */
@media (prefers-color-scheme: dark) {
  .reader-container {
    background: #0a0a0a;
  }
}

/* Smooth scrolling for touch devices */
.reader-wrapper {
  -webkit-overflow-scrolling: touch;
}
</style>