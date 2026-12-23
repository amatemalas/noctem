<template>
  <section id="portfolio" class="noctem-gallery">
    <div class="noctem-gallery__ambient" />
    
    <div class="noctem-gallery__container">
      <div class="noctem-gallery__header" data-aos="fade-up">
        <span class="noctem-gallery__label">Portfolio</span>
        <h2 class="noctem-gallery__title">
          <p>
            Trabajos
            <span class="noctem-gallery__rotator">
              <span class="noctem-gallery__rotator-mask">
                <strong
                  v-for="(word, i) in rotatorWords"
                  :key="i"
                  class="noctem-gallery__rotator-word"
                  :class="{ 'noctem-gallery__rotator-word--dup': i >= featuredWords.length }"
                  :style="{ animationDelay: `${i * 1.5}s` }"
                >{{ word }}</strong>
              </span>
            </span>
          </p>
        </h2>
        <div class="noctem-gallery__line" />
      </div>
    </div>

    <div v-if="pending" class="noctem-gallery__loading">
      <span class="noctem-gallery__loading-text">Cargando...</span>
    </div>

    <div v-else-if="error || !galleryItems.length" class="noctem-gallery__error">
      <span class="noctem-gallery__error-text">No se pudieron cargar los trabajos</span>
    </div>

    <div v-else class="noctem-gallery__carousel">
      <div
        ref="trackRef"
        class="noctem-gallery__track"
        :style="{ '--marquee-move': `${marqueeMove}px` }"
      >
        <div
          v-for="(set, s) in carouselSets"
          :key="s"
          class="noctem-gallery__set"
          aria-hidden="s > 0"
        >
          <article
            v-for="item in set"
            :key="item.slug"
            class="noctem-gallery__card"
            @click="$router.push(`/trabajos/${item.slug}`)"
          >
<div class="noctem-gallery__media">
                <div v-if="item.mediaType || item.isTop" class="noctem-gallery__badges">
                  <span v-if="item.isTop" class="noctem-gallery__media-badge">🔥 +100k views</span>
                  <span v-if="item.mediaType" class="noctem-gallery__media-badge">{{ item.mediaType }}</span>
                </div>
                <img
                  v-if="!item.isVideoMain && item.mainVisual"
                  :src="item.mainVisual"
                  :alt="item.name"
                  class="noctem-gallery__img"
                  loading="lazy"
                />
                <video
                  v-if="item.isVideoMain"
                  ref="lazyVideos"
                  :data-src="item.mainVisual"
                  class="noctem-gallery__video noctem-gallery__video--main"
                  muted
                  loop
                  playsinline
                  autoplay
                  preload="none"
                  tabindex="-1"
                />
                <video
                  v-else-if="item.videoThumb"
                  ref="lazyVideos"
                  :data-src="item.videoThumb"
                  class="noctem-gallery__video"
                  muted
                  loop
                  playsinline
                  autoplay
                  preload="none"
                  tabindex="-1"
                />
              <div class="noctem-gallery__overlay">
                <div class="noctem-gallery__info">
                  <h3 class="noctem-gallery__name">{{ item.name }}</h3>
                  <span class="noctem-gallery__category">{{ item.category }}</span>
                </div>
              </div>
            </div>
          </article>
        </div>
      </div>
    </div>

    <div v-if="galleryItems.length" class="noctem-gallery__cta-wrap">
      <button type="button" class="noctem-gallery__cta" @click="$router.push('/trabajos')">
        <span class="noctem-gallery__cta-bg" />
        <span class="noctem-gallery__cta-text">
          <span class="noctem-gallery__cta-label noctem-gallery__cta-label--default">Ver todos los trabajos</span>
          <span class="noctem-gallery__cta-label noctem-gallery__cta-label--hover" aria-hidden="true">Always us</span>
        </span>
      </button>
    </div>
  </section>
</template>

<script setup lang="ts">
const config = useRuntimeConfig()

const { data: works, pending, error } = await useFetch(`${config.public.apiEndpoint}/works`, {
  transform: (response: any) => {
    const isVideo = (src: string): boolean => /\.(mp4|webm|mov|m4v)$/i.test((src || '').split('?')[0])
    const arr = response.data || []
    return arr.slice(0, 12).map((work: any) => {
      const images = Array.isArray(work.images) ? work.images : []
      const mainVisual = work.image || images[0] || ''
      const hasPhoto = images.some((src: string) => !isVideo(src))
      const hasVideo = images.some(isVideo) || (Array.isArray(work.videos) && work.videos.length > 0)
      let mediaType = ''
      if (hasPhoto && hasVideo) mediaType = '🎥 Foto / Vídeo'
      else if (hasPhoto) mediaType = '📸 Foto'
      else if (hasVideo) mediaType = '🎥 Vídeo'
      return {
        id: work.id,
        mainVisual,
        isVideoMain: !!mainVisual && isVideo(mainVisual),
        videoThumb: images.find(isVideo) || '',
        alt: work.title,
        name: work.title,
        slug: work.slug,
        category: work.tags?.[0] || work.slug,
        mediaType,
        isTop: work.is_top === true || work.is_top === 1
      }
    })
  }
})

interface Work {
  id: number
  mainVisual: string
  isVideoMain: boolean
  videoThumb: string
  name: string
  slug: string
  category: string
  mediaType: string
  isTop: boolean
}

const featuredWords = ['Seleccionados', 'Destacados', 'Elegidos']
const rotatorWords = [...featuredWords, featuredWords[1]]
const galleryItems = computed<Work[]>(() => works.value || [])
const carouselSets = computed(() => [galleryItems.value, galleryItems.value, galleryItems.value])
const lazyVideos = ref<HTMLVideoElement[]>([])

const trackRef = ref<HTMLElement | null>(null)
const marqueeMove = ref(0)

const measureMarquee = () => {
  const track = trackRef.value
  const set = track?.querySelector<HTMLElement>('.noctem-gallery__set')
  marqueeMove.value = set ? Math.round(set.getBoundingClientRect().width) : 0
}

let videoObserver: IntersectionObserver | null = null

onMounted(() => {
  measureMarquee()
  window.addEventListener('resize', measureMarquee)

  videoObserver = new IntersectionObserver((entries) => {
    for (const entry of entries) {
      const video = entry.target as HTMLVideoElement
      if (entry.isIntersecting) {
        if (!video.src && video.dataset.src) {
          video.src = video.dataset.src
        }
        video.play().catch(() => {})
      } else {
        video.pause()
      }
    }
  }, { rootMargin: '200px' })

  for (const video of lazyVideos.value) {
    videoObserver.observe(video)
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', measureMarquee)
  videoObserver?.disconnect()
})

watch(lazyVideos, (newEls, oldEls) => {
  if (!videoObserver) return
  if (oldEls) {
    for (const el of oldEls) {
      videoObserver.unobserve(el)
    }
  }
  if (newEls) {
    for (const el of newEls) {
      videoObserver.observe(el)
    }
  }
})
</script>

<style lang="scss" scoped>
.noctem-gallery {
  position: relative;
  padding: 8rem 0;
  background-color: var(--color-black-rich);
  overflow: hidden;

  @media (min-width: 1024px) {
    padding: 11rem 0;
  }

  &__ambient {
    position: absolute;
    width: 400px;
    height: 400px;
    border-radius: 50%;
    background: radial-gradient(circle, var(--color-orange-glow-xlight) 0%, transparent 70%);
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    animation: breathe 8s ease-in-out infinite;
    pointer-events: none;
  }

  &__container {
    max-width: 80rem;
    margin: 0 auto;
    padding: 0 1.5rem;

    @media (min-width: 1024px) {
      padding: 0 3rem;
    }
  }

  &__header {
    margin-bottom: 5rem;
    position: relative;
  }

  &__label {
    display: inline-block;
    font-family: var(--font-body);
    font-size: 0.75rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--color-orange-bulb);
    margin-bottom: 1.5rem;
  }

  &__title {
    font-family: var(--font-display);
    font-size: 3rem;
    color: var(--color-cream);
    line-height: 1.05;
    margin-bottom: 2rem;

    @media (min-width: 1024px) {
      font-size: 3.75rem;
    }

    @media (min-width: 1280px) {
      font-size: 4.5rem;
    }
  }

  &__rotator {
    position: relative;
    display: inline-block;
    height: 1.1em;
    overflow: hidden;
    vertical-align: bottom;

    &-mask {
      position: relative;
      display: block;
      animation: noctem-rotator 6s linear infinite;
    }

    &-word {
      display: block;
      font-style: italic;
      line-height: 1.1;
      white-space: nowrap;
      background: linear-gradient(
        180deg,
        var(--color-orange-bulb-light) 0%,
        var(--color-orange-bulb) 55%,
        var(--color-orange-bulb-dark) 100%
      );
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      color: transparent;
      animation: noctem-word 6s linear infinite;
    }
  }

  &__line {
    height: 1px;
    background-color: var(--color-orange-glow-strong);
    max-width: 80px;
  }

  &__cta-wrap {
    display: flex;
    justify-content: center;
    margin-top: 4rem;

    @media (min-width: 1024px) {
      margin-top: 5rem;
    }
  }

  &__cta {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 1rem 2.5rem;
    overflow: hidden;
    cursor: pointer;
    border: 1px solid var(--color-orange-glow-strong);
    background: transparent;
    transition: border-color 0.5s ease;

    &-bg {
      position: absolute;
      inset: 0;
      background-color: var(--color-orange-bulb);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.7s var(--ease-out-expo);
    }

    &-text {
      position: relative;
      z-index: 10;
      display: inline-grid;
      font-family: var(--font-body);
      font-size: 0.875rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--color-orange-bulb);
      transition: color 0.5s ease;
    }

    &-label {
      grid-area: 1 / 1;
      transition: opacity 0.35s ease, transform 0.35s var(--ease-out-expo);

      &--hover {
        opacity: 0;
        transform: translateY(0.6em);
      }
    }

    &:hover {
      .noctem-gallery__cta-bg {
        transform: scaleX(1);
      }

      .noctem-gallery__cta-text {
        color: var(--color-black-deep);
      }

      .noctem-gallery__cta-label--default {
        opacity: 0;
        transform: translateY(-0.6em);
      }

      .noctem-gallery__cta-label--hover {
        opacity: 1;
        transform: translateY(0);
      }
    }
  }

  &__carousel {
    width: 100vw;
    margin-left: calc(50% - 50vw);
    overflow: hidden;
    padding: 0 clamp(1.5rem, 4vw, 3rem);

    -webkit-mask-image: linear-gradient(to right, transparent 0, black 5%, black 95%, transparent 100%);
    mask-image: linear-gradient(to right, transparent 0, black 5%, black 95%, transparent 100%);

    &:hover .noctem-gallery__track {
      animation-play-state: paused;
    }
  }

  &__track {
    display: flex;
    width: max-content;
    will-change: transform;
    animation: noctem-scroll 25s linear infinite;
  }

  &__set {
    display: flex;
    gap: 1.5rem;
    padding-right: 1.5rem;
  }

  &__card {
    position: relative;
    width: clamp(260px, 42vw, 400px);
    flex-shrink: 0;
    cursor: pointer;

    &::before {
      content: "";
      position: absolute;
      inset: 0;
      border: 1px solid var(--color-orange-glow-soft);
      opacity: 0;
      transition: opacity 0.5s ease;
      z-index: 10;
      pointer-events: none;
    }

    &:hover {
      &::before {
        opacity: 1;
      }

      .noctem-gallery__img {
        transform: scale(1.06);
        filter: grayscale(0%) brightness(1);
      }

      .noctem-gallery__overlay {
        opacity: 1;
      }

      .noctem-gallery__name {
        color: var(--color-orange-bulb);
      }
    }
  }

  &__media {
    position: relative;
    aspect-ratio: 3 / 5;
    overflow: hidden;
    background-color: var(--color-black-soft);
  }

  &__img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    filter: grayscale(30%) brightness(0.85);
    transition: transform 0.8s var(--ease-out-expo), filter 0.8s var(--ease-out-expo);
  }

  &__video {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  &__overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to top,
      rgba(5, 5, 5, 0.85) 0%,
      rgba(5, 5, 5, 0.15) 55%,
      transparent 100%
    );
    opacity: 0;
    transition: opacity 0.5s ease;
    display: flex;
    align-items: flex-end;
  }

  &__info {
    padding: 1.5rem;
    width: 100%;
  }

  &__name {
    font-family: var(--font-display);
    font-size: 1.5rem;
    color: var(--color-cream);
    margin-bottom: 0.25rem;
    transition: color 0.5s ease;
  }

  &__category {
    font-family: var(--font-body);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--color-cream-dim);
  }

  &__badges {
    position: absolute;
    top: 0.875rem;
    right: 0.875rem;
    z-index: 5;
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 0.5rem;
    max-width: calc(100% - 1.75rem);
  }

  &__media-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    font-family: var(--font-body);
    font-size: 0.75rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    white-space: nowrap;
    color: var(--color-orange-bulb);
    border: 1px solid var(--color-orange-glow-soft);
    background-color: rgba(5, 5, 5, 0.55);
    backdrop-filter: blur(6px);
    -webkit-backdrop-filter: blur(6px);
    padding: 0.4rem 0.75rem;
  }

  &__loading,
  &__error {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 300px;
  }

  &__loading-text,
  &__error-text {
    font-family: var(--font-body);
    font-size: 1rem;
    color: var(--color-gray-warm);
    letter-spacing: 0.1em;
  }
}

@keyframes noctem-scroll {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(calc(var(--marquee-move, 0px) * -1));
  }
}

@keyframes noctem-rotator {
  0%, 24.99% {
    transform: translateY(0);
  }
  25%, 49.99% {
    transform: translateY(-25%);
  }
  50%, 74.99% {
    transform: translateY(-50%);
  }
  75%, 99.99% {
    transform: translateY(-75%);
  }
  100% {
    transform: translateY(0);
  }
}

@keyframes noctem-word {
  0% {
    transform: translateY(0.6em);
    opacity: 0;
    animation-timing-function: cubic-bezier(0.16, 1, 0.3, 1);
  }
  7% {
    transform: translateY(0);
    opacity: 1;
    animation-timing-function: linear;
  }
  18% {
    transform: translateY(0);
    opacity: 1;
    animation-timing-function: cubic-bezier(0.7, 0, 1, 0.4);
  }
  25% {
    transform: translateY(-0.4em);
    opacity: 0;
  }
  100% {
    transform: translateY(-0.4em);
    opacity: 0;
  }
}
</style>
