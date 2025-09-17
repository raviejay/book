<template>
  <div class="slider-container">
    <div class="slider-wrapper" ref="sliderWrapper">
      <div 
        class="slider-track" 
        :style="{ transform: `translateX(-${currentSlide * 100}%)` }"
        @touchstart="handleTouchStart"
        @touchmove="handleTouchMove"
        @touchend="handleTouchEnd"
      >
        <div 
          class="slide" 
          v-for="(image, index) in images" 
          :key="index"
        >
          <img 
            :src="image.src" 
            :alt="image.alt"
            @dragstart.prevent
          />
        </div>
      </div>
    </div>

    <!-- Navigation dots -->
    <div class="dots-container">
      <button 
        class="dot" 
        v-for="(_, index) in images" 
        :key="index"
        :class="{ active: currentSlide === index }"
        @click="goToSlide(index)"
      ></button>
    </div>

    <!-- Navigation arrows -->
    <button 
      class="nav-arrow nav-arrow-left" 
      @click="prevSlide"
      :disabled="currentSlide === 0"
    >
      &#8249;
    </button>
    <button 
      class="nav-arrow nav-arrow-right" 
      @click="nextSlide"
      :disabled="currentSlide === images.length - 1"
    >
      &#8250;
    </button>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// Import your images from assets folder
import image1 from '@/assets/1.png'  // Replace with your actual image names
import image2 from '@/assets/2.png'  // Replace with your actual image names
import image3 from '@/assets/3.png'  // Replace with your actual image names

const currentSlide = ref(0)
const sliderWrapper = ref(null)

// Your 3 images from assets folder
const images = reactive([
  {
    src: image1,
    alt: 'Image 1'
  },
  {
    src: image2,
    alt: 'Image 2'
  },
  {
    src: image3,
    alt: 'Image 3'
  }
])

// Touch handling for mobile
const touch = reactive({
  startX: 0,
  endX: 0,
  threshold: 50
})

const handleTouchStart = (e) => {
  touch.startX = e.touches[0].clientX
}

const handleTouchMove = (e) => {
  touch.endX = e.touches[0].clientX
}

const handleTouchEnd = () => {
  const diff = touch.startX - touch.endX
  
  if (Math.abs(diff) > touch.threshold) {
    if (diff > 0 && currentSlide.value < images.length - 1) {
      nextSlide()
    } else if (diff < 0 && currentSlide.value > 0) {
      prevSlide()
    }
  }
}

// Navigation functions
const nextSlide = () => {
  if (currentSlide.value < images.length - 1) {
    currentSlide.value++
  }
}

const prevSlide = () => {
  if (currentSlide.value > 0) {
    currentSlide.value--
  }
}

const goToSlide = (index) => {
  currentSlide.value = index
}
</script>

<style scoped>
.slider-container {
  position: relative;
  width: 100%;
  max-width: 600px; /* Narrower width */
  height: 100vh; /* Full viewport height */
  margin: 0 auto; /* Center it */
  background: #f8f9fa;
  overflow: hidden;
}

.slider-wrapper {
  position: relative;
  width: 100%;
  height: 100%; /* Take full height of container */
  overflow: hidden;
}

.slider-track {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 0.4s ease-in-out;
}

.slide {
  flex: none;
  width: 100%;
  height: 100%;
  position: relative;
}

.slide img {
  width: 100%;
  height: 100%;
  object-fit: contain; /* Show full image without cropping */
  object-position: center;
  display: block;
  user-select: none;
  background: #000; /* Black background for letterboxing */
}

/* Navigation arrows */
.nav-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.9);
  color: #333;
  border: none;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
  z-index: 10;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.nav-arrow:hover:not(:disabled) {
  background: white;
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.nav-arrow:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.nav-arrow-left {
  left: 15px;
}

.nav-arrow-right {
  right: 15px;
}

/* Dots navigation */
.dots-container {
  display: flex;
  justify-content: center;
  gap: 10px;
  padding: 20px;
  background: rgba(0, 0, 0, 0.02);
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  border: 2px solid #ddd;
  background: transparent;
  cursor: pointer;
  transition: all 0.3s ease;
}

.dot.active {
  background: #007bff;
  border-color: #007bff;
  transform: scale(1.2);
}

.dot:hover {
  border-color: #007bff;
  background: rgba(0, 123, 255, 0.3);
}

/* Mobile responsive */
@media (max-width: 768px) {
  .slider-container {
    height: 100vh !important; /* Keep full height on mobile */
    max-width: 400px !important; /* Force narrower width on mobile */
    width: 400px !important; /* Explicitly set width */
  }
  
  .nav-arrow {
    width: 40px;
    height: 40px;
    font-size: 18px;
  }
  
  .nav-arrow-left {
    left: 10px;
  }
  
  .nav-arrow-right {
    right: 10px;
  }
  
  .dots-container {
    padding: 15px;
    gap: 8px;
  }
  
  .dot {
    width: 10px;
    height: 10px;
  }
}

/* Extra small screens */
@media (max-width: 480px) {
  .slider-container {
    width: 350px !important;
    max-width: 350px !important;
  }
  
  .nav-arrow {
    width: 35px;
    height: 35px;
    font-size: 16px;
  }
  
  .nav-arrow-left {
    left: 8px;
  }
  
  .nav-arrow-right {
    right: 8px;
  }
}
</style>