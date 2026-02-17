<template>
  <q-page class="landing-page bg-white text-black">
    <!-- Floating Navigation -->
    <nav
      class="fixed-top q-px-md q-py-sm flex justify-between items-center z-max"
      :class="{ 'nav-scrolled': isScrolled }"
    >
      <div class="text-h5 font-heading text-weight-bold tracking-widest cursor-pointer">
        GHN<span class="text-weight-light">TUTO</span>
      </div>
      <div class="desktop-only absolute-center">
        <a href="#vision" class="nav-link q-mx-md">Vision</a>
        <a href="#features" class="nav-link q-mx-md">System</a>
      </div>
      <q-btn flat round icon="menu" class="mobile-only" />
      <div class="desktop-only">
        <q-btn outline rounded no-caps label="Login" class="q-px-lg hover-invert" />
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-section relative-position flex flex-center overflow-hidden">
      <!-- Parallax Background Image -->
      <div class="hero-bg absolute-full">
        <q-img
          src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&q=80&w=2000"
          class="fit"
          style="filter: grayscale(100%) brightness(0.6)"
          :style="{ transform: `translateY(${scrollY * 0.5}px)` }"
        />
        <div class="absolute-full hero-overlay"></div>
      </div>

      <div class="container relative-position z-top text-center text-white q-pa-md">
        <div
          class="badge-pill q-mx-auto q-mb-lg fade-in-up bg-white text-black"
          style="animation-delay: 0.1s; border: none"
        >
          <q-icon name="stars" size="14px" />
          <span class="q-ml-sm text-uppercase text-caption text-weight-bolder tracking-widest"
            >100% Free & Open Source</span
          >
        </div>

        <h1
          class="hero-title font-heading q-mb-lg fade-in-up text-weight-light"
          style="animation-delay: 0.2s"
        >
          Education <br />
          <span class="text-italic text-weight-regular">Reimagined.</span>
        </h1>

        <p
          class="hero-subtitle font-body text-grey-4 q-mb-xl q-mx-auto fade-in-up text-weight-light leading-relaxed"
          style="animation-delay: 0.3s; max-width: 600px"
        >
          A masterclass in tuition management. We've stripped away the noise to provide a pristine,
          intelligent platform for the modern institute.
        </p>

        <div
          class="flex flex-center q-gutter-sm fade-in-up hero-buttons"
          style="animation-delay: 0.4s"
        >
          <q-btn
            unelevated
            rounded
            color="white"
            text-color="black"
            class="q-px-lg q-py-sm text-weight-bold letter-spacing-1 hover-scale hero-btn"
            label="Get Started"
            no-caps
          />
          <q-btn
            flat
            rounded
            color="white"
            class="q-px-lg q-py-sm text-weight-bold letter-spacing-1 hover-underline hero-btn"
            label="Watch Showreel"
            icon="play_circle"
            no-caps
          />
        </div>
      </div>

      <!-- Scroll Mouse -->
      <div class="absolute-bottom text-center q-pb-xl fade-out-scroll">
        <div class="mouse-icon">
          <div class="wheel"></div>
        </div>
      </div>
    </section>

    <!-- Vision / Split Section -->
    <section id="vision" class="section-padding container">
      <div class="row items-center q-col-gutter-xl">
        <div class="col-12 col-md-6 reveal-item">
          <h2 class="vision-title font-heading text-weight-medium q-mb-md">
            Simplicity is the <br />
            <span class="text-italic text-grey-6">ultimate sophistication.</span>
          </h2>
          <div class="divider-line bg-black q-my-lg"></div>
          <p class="text-h6 font-body text-grey-8 text-weight-light leading-relaxed">
            GHN Tuto isn't just software; it's an operating system for your educational empire. We
            automate the mundane—attendance, billing, scheduling—allowing you to focus on the
            exceptional.
          </p>

          <div class="row q-mt-xl q-col-gutter-lg">
            <div class="col-6">
              <div class="text-h3 font-heading text-weight-bold counter">
                {{ animatedStats.institutes }}+
              </div>
              <div class="text-caption text-uppercase tracking-widest q-mt-sm">Institutes</div>
            </div>
            <div class="col-6">
              <div class="text-h3 font-heading text-weight-bold counter">
                {{ animatedStats.students }}k+
              </div>
              <div class="text-caption text-uppercase tracking-widest q-mt-sm">Daily Users</div>
            </div>
          </div>
        </div>
        <div class="col-12 col-md-6 reveal-item">
          <div class="image-stack relative-position">
            <q-img
              src="https://images.unsplash.com/photo-1497215728101-856f4ea42174?auto=format&fit=crop&q=80&w=800"
              class="rounded-borders shadow-20 img-back animate-float"
              style="filter: grayscale(100%)"
            />
            <q-img
              src="https://images.unsplash.com/photo-1531403009284-440f080d1e12?auto=format&fit=crop&q=80&w=800"
              class="rounded-borders shadow-20 img-front absolute-bottom-right animate-float-delayed"
              style="filter: grayscale(100%)"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Bento Grid Features -->
    <section id="features" class="bg-grey-1" style="padding: 60px 24px 100px">
      <div class="container">
        <div class="text-center q-mb-xl reveal-item">
          <div
            class="text-subtitle1 text-grey-6 tracking-widest q-mb-sm text-uppercase text-weight-bold"
          >
            ARCHITECTURE
          </div>
          <h2 class="text-h3 font-heading q-mb-md">Core Modules</h2>
          <div class="divider-line bg-black q-mx-auto" style="width: 60px; height: 3px"></div>
        </div>

        <div class="bento-grid">
          <!-- Large Item -->
          <div class="bento-item large bg-black text-white q-pa-none reveal-item overflow-hidden">
            <div class="row full-height">
              <div class="col-12 col-md-6 q-pa-lg q-pa-md-xl flex column justify-center">
                <q-icon name="qr_code_scanner" size="4rem" class="q-mb-lg text-grey-4" />
                <h3 class="text-h4 font-heading q-mb-md">Smart Attendance</h3>
                <p class="text-grey-5 font-body leading-relaxed">
                  Lightning fast QR check-ins. Real-time parent notifications. Absenteeism
                  analytics. The most robust entry system ever built.
                </p>
                <div class="q-mt-lg">
                  <q-btn outline color="white" rounded label="Explore" no-caps />
                </div>
              </div>
              <div class="col-12 col-md-6 relative-position desktop-only">
                <q-img
                  src="https://images.unsplash.com/photo-1555421689-491a97ff2040?auto=format&fit=crop&q=80&w=800"
                  class="absolute-full fit"
                  style="filter: grayscale(100%)"
                />
                <div
                  class="absolute-full"
                  style="
                    background: linear-gradient(
                      to right,
                      rgba(0, 0, 0, 1) 0%,
                      rgba(0, 0, 0, 0) 100%
                    );
                  "
                ></div>
              </div>
            </div>
          </div>

          <!-- Tall Item -->
          <div
            class="bento-item tall bg-white shadow-1 q-pa-lg reveal-item relative-position overflow-hidden"
          >
            <q-img
              src="https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?auto=format&fit=crop&q=80&w=600"
              class="absolute-full fit"
              style="filter: grayscale(100%); opacity: 0.1"
            />
            <div class="relative-position z-top">
              <q-icon name="payments" size="3rem" class="q-mb-md" />
              <h4 class="text-h5 font-heading q-mb-sm">Finance Suite</h4>
              <p class="text-grey-7 font-body text-caption">
                Automated invoicing and revenue forecasting.
              </p>
            </div>
          </div>

          <!-- Standard Items -->
          <div
            class="bento-item bg-white shadow-1 q-pa-lg reveal-item relative-position overflow-hidden"
          >
            <q-img
              src="https://images.unsplash.com/photo-1434030216411-0b793f4b4173?auto=format&fit=crop&q=80&w=600"
              class="absolute-full fit"
              style="filter: grayscale(100%); opacity: 0.1"
            />
            <div class="relative-position z-top">
              <q-icon name="school" size="3rem" class="q-mb-md" />
              <h4 class="text-h5 font-heading q-mb-sm">LMS Integration</h4>
              <p class="text-grey-7 font-body text-caption">
                Homework, exams, and grading in one flow.
              </p>
            </div>
          </div>

          <div
            class="bento-item bg-black text-white shadow-1 q-pa-lg reveal-item relative-position overflow-hidden"
          >
            <q-img
              src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&q=80&w=600"
              class="absolute-full fit"
              style="filter: grayscale(100%); opacity: 0.4"
            />
            <div class="relative-position z-top">
              <q-icon name="insights" size="3rem" class="q-mb-md" />
              <h4 class="text-h5 font-heading q-mb-sm">Deep Analytics</h4>
              <p class="text-grey-4 font-body text-caption">
                Data-driven decisions for institute growth.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Marquee Trust Section -->
    <section class="q-py-xl overflow-hidden bg-black text-white">
      <div class="marquee-container">
        <div class="marquee-content marquee-text font-heading text-weight-thin opacity-20">
          DESIGNED FOR EXCELLENCE &bull; TRUSTED BY LEADERS &bull; BUILT FOR SCALE &bull; DESIGNED
          FOR EXCELLENCE &bull; TRUSTED BY LEADERS &bull; BUILT FOR SCALE &bull;
        </div>
      </div>
    </section>

    <!-- Pricing / CTA -->
    <!-- Community / Open Source Section -->
    <!-- Community / Open Source Section -->
    <section id="community" class="relative-position section-padding text-center overflow-hidden">
      <!-- Background Image -->
      <q-img
        src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&q=80&w=2000"
        class="absolute-full fit"
        style="filter: grayscale(100%) brightness(0.4)"
      />

      <div class="container relative-position z-top text-white">
        <div class="reveal-item">
          <h2 class="community-title font-heading q-mb-lg">Democratizing Education</h2>
          <p
            class="community-subtitle text-grey-4 font-body q-mb-xl q-pb-md"
            style="max-width: 700px; margin: 0 auto"
          >
            GHN Tuto is proud to be 100% Free and Open Source. We believe powerful educational tools
            should be accessible to everyone. NO hidden fees. NO premium plans. Just pure code.
          </p>

          <div class="row justify-center q-gutter-md">
            <q-btn
              unelevated
              rounded
              color="white"
              text-color="black"
              class="q-px-lg q-py-sm text-weight-bold letter-spacing-1 hover-scale"
              label="View on GitHub"
              icon="code"
              no-caps
              href="https://github.com"
              target="_blank"
            />
            <q-btn
              outline
              rounded
              color="white"
              class="q-px-lg q-py-sm text-weight-bold letter-spacing-1 hover-invert-dark"
              label="Download Now"
              icon="download"
              no-caps
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black text-white q-py-xl q-px-md">
      <div class="container">
        <div class="row justify-between items-end q-col-gutter-md">
          <div class="col-12 col-md-6">
            <div class="text-h5 font-heading text-weight-bold q-mb-md">GHN TUTO</div>
            <div class="text-caption text-grey-6" style="max-width: 300px">
              © 2026 GHN Inc. <br />
              Crafted with precision in monochromatic style.
            </div>
          </div>
          <div class="col-12 col-md-6 footer-links q-mt-md">
            <div class="q-gutter-x-md">
              <a href="#" class="text-grey-5 hover-white no-decoration text-caption"
                >Privacy Policy</a
              >
              <a href="#" class="text-grey-5 hover-white no-decoration text-caption"
                >Terms of Service</a
              >
              <a href="#" class="text-grey-5 hover-white no-decoration text-caption">Contact</a>
            </div>
          </div>
        </div>
      </div>
    </footer>
  </q-page>
</template>

<script setup>
import { ref, onMounted, onUnmounted, reactive } from 'vue'

// -- Scroll Logic --
const scrollY = ref(0)
const isScrolled = ref(false)

const handleScroll = () => {
  scrollY.value = window.scrollY
  isScrolled.value = window.scrollY > 50

  // Check reveal items
  revealItems()
}

// -- Reveal on Scroll --
const revealItems = () => {
  const items = document.querySelectorAll('.reveal-item')
  const triggerBottom = window.innerHeight * 0.8

  items.forEach((item) => {
    const boxTop = item.getBoundingClientRect().top
    if (boxTop < triggerBottom) {
      item.classList.add('active')
    }
  })
}

// -- Animated Stats --
const animatedStats = reactive({
  institutes: 0,
  students: 0,
})

const animateValue = (key, start, end, duration) => {
  let startTimestamp = null
  const step = (timestamp) => {
    if (!startTimestamp) startTimestamp = timestamp
    const progress = Math.min((timestamp - startTimestamp) / duration, 1)
    animatedStats[key] = Math.floor(progress * (end - start) + start)
    if (progress < 1) {
      window.requestAnimationFrame(step)
    }
  }
  window.requestAnimationFrame(step)
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)

  // Trigger initial reveal
  setTimeout(revealItems, 100)

  // Start stats animation after a delay
  setTimeout(() => {
    animateValue('institutes', 0, 50, 2000)
    animateValue('students', 0, 25, 2000)
  }, 1000)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style lang="scss" scoped>
/* --- Design Tokens --- */
:root {
  --font-heading: 'Cormorant Garamond', serif;
  --font-body: 'Outfit', sans-serif;
}

.font-heading {
  font-family: 'Cormorant Garamond', serif;
}
.font-body {
  font-family: 'Outfit', sans-serif;
}

.landing-page {
  font-family: 'Outfit', sans-serif;
  scroll-behavior: smooth;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

/* --- Navigation --- */
nav {
  transition: all 0.3s ease;
  background: transparent;
  color: white; /* Start white for hero */
}

.nav-scrolled {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  color: black;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.05);
}

.nav-link {
  text-decoration: none;
  color: inherit;
  font-weight: 500;
  position: relative;

  &::after {
    content: '';
    position: absolute;
    width: 0;
    height: 1px;
    bottom: -4px;
    left: 0;
    background-color: currentColor;
    transition: width 0.3s;
  }

  &:hover::after {
    width: 100%;
  }
}

/* --- Hero --- */
.hero-section {
  height: 100vh;
  min-height: 600px;
  background: black;
}

.hero-overlay {
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.3) 0%, rgba(0, 0, 0, 0.8) 100%);
}

.hero-title {
  font-size: 5rem;
  line-height: 0.9;

  @media (max-width: 900px) {
    font-size: 4rem;
  }
  @media (max-width: 600px) {
    font-size: 2.8rem;
  }
}

.hero-subtitle {
  font-size: 1.15rem;

  @media (max-width: 600px) {
    font-size: 0.95rem;
  }
}

.hero-buttons {
  @media (max-width: 600px) {
    flex-direction: column;
    align-items: center;
  }
}

.hero-btn {
  @media (max-width: 600px) {
    width: 100%;
    max-width: 280px;
  }
}

.badge-pill {
  display: inline-flex;
  align-items: center;
  padding: 8px 16px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 50px;
  backdrop-filter: blur(5px);
}

/* --- Mouse Scroll Animation --- */
.mouse-icon {
  width: 30px;
  height: 50px;
  border: 2px solid rgba(255, 255, 255, 0.5);
  border-radius: 20px;
  margin: 0 auto;
  position: relative;

  .wheel {
    width: 4px;
    height: 8px;
    background: white;
    border-radius: 2px;
    position: absolute;
    top: 10px;
    left: 50%;
    transform: translateX(-50%);
    animation: scrollWheel 1.5s infinite;
  }
}

@keyframes scrollWheel {
  0% {
    opacity: 1;
    top: 10px;
  }
  100% {
    opacity: 0;
    top: 25px;
  }
}

.fade-out-scroll {
  transition: opacity 0.5s;
}

/* --- Bento Grid --- */
.bento-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 300px);
  gap: 24px;

  @media (max-width: 900px) {
    grid-template-columns: 1fr;
    grid-template-rows: auto;
  }
}

.bento-item {
  border-radius: 24px;
  transition:
    transform 0.4s ease,
    box-shadow 0.4s ease;
  border: 1px solid rgba(0, 0, 0, 0.05);

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
  }

  @media (max-width: 900px) {
    min-height: 200px;
  }
}

.bento-item.large {
  grid-column: span 2;
  grid-row: span 2;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;

  @media (max-width: 900px) {
    grid-column: span 1;
    grid-row: span 1;
    min-height: 350px;
  }
}

.bento-item.tall {
  @media (max-width: 900px) {
    min-height: 200px;
  }
}

/* --- Reveal Animation --- */
.reveal-item {
  opacity: 0;
  transform: translateY(80px);
  transition: all 1s cubic-bezier(0.22, 1, 0.36, 1);
}

.reveal-item.active {
  opacity: 1;
  transform: translateY(0);
}

/* --- New Animations --- */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in-up {
  opacity: 0;
  animation: fadeInUp 1s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

.animate-float {
  animation: float 6s ease-in-out infinite;
}

.animate-float-delayed {
  animation: float 7s ease-in-out infinite;
  animation-delay: 1.5s;
}

/* --- Marquee --- */
.marquee-container {
  width: 100%;
  white-space: nowrap;
}

.marquee-content {
  display: inline-block;
  animation: marquee 30s linear infinite;
}

@keyframes marquee {
  0% {
    transform: translateX(100%);
  }
  100% {
    transform: translateX(-100%);
  }
}

/* --- Utilities --- */
.tracking-widest {
  letter-spacing: 0.15em;
}
.leading-relaxed {
  line-height: 1.7;
}
.list-none {
  list-style: none;
}
.no-decoration {
  text-decoration: none;
}
.section-padding {
  padding: 100px 24px;

  @media (max-width: 600px) {
    padding: 60px 16px;
  }
}

/* --- Vision Section --- */
.vision-title {
  font-size: 2.8rem;

  @media (max-width: 600px) {
    font-size: 1.8rem;
  }
}

/* --- Community Section --- */
.community-title {
  font-size: 2.8rem;

  @media (max-width: 600px) {
    font-size: 1.8rem;
  }
}

.community-subtitle {
  font-size: 1.15rem;

  @media (max-width: 600px) {
    font-size: 0.95rem;
  }
}

/* --- Marquee --- */
.marquee-text {
  font-size: 2.8rem;

  @media (max-width: 600px) {
    font-size: 1.5rem;
  }
}

/* --- Footer --- */
.footer-links {
  text-align: right;

  @media (max-width: 900px) {
    text-align: left;
  }
}

.hover-invert {
  transition: all 0.3s;
  &:hover {
    background: white;
    color: black;
  }
}

.hover-invert-dark {
  transition: all 0.3s;
  &:hover {
    background: black;
    color: white;
    border-color: black;
  }
}

.hover-scale:hover {
  transform: scale(1.05);
}

.bg-black {
  background-color: #000000 !important;
}
.text-black {
  color: #000000 !important;
}

/* Image Stack */
.image-stack {
  height: 500px;
  @media (max-width: 900px) {
    height: 400px;
  }
  @media (max-width: 600px) {
    height: 280px;
  }
}
.img-back {
  width: 80%;
  height: 80%;
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1;

  @media (max-width: 600px) {
    width: 85%;
    height: 85%;
  }
}
.img-front {
  width: 60%;
  height: 60%;
  z-index: 2;
  border: 8px solid white;

  @media (max-width: 600px) {
    width: 55%;
    height: 55%;
    border-width: 4px;
  }
}
</style>
