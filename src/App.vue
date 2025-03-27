<template>
  <div class="max-w-[1150px] mx-auto py-5 max-[1209px]:px-12 scroll-smooth">
    <Navbar></Navbar>

    <!-- HERO SECTION -->
    <main class="max-width">
      <div
        class="min-[821px]:mt-16 flex max-[821px]:flex-col gap-36"
        data-aos="fade-right"
        data-aos-duration="1300"
      >
        <div class="">
          <h1
            class="text-white text-[70px] center max-[821px]:text-[50px] max-[500px]:text-[35px] line font-extrabold"
          >
            SAMUEL ODILI
            <span
              class="text-purple min-[821px]:block max-[821px]:hidden font-extrabold"
            >
              FRONT-END <br />
              DEVELOPER</span
            >
            <span
              class="text-purple min-[821px]:hidden max-[821px]:block font-extrabold"
            >
              FRONT-END DEVELOPER</span
            >
          </h1>
          <img
            src="../public/images/line.png"
            class="w-[371px] max-[500px]:w-[200px] block max-[821px]:mx-auto"
          />

          <div class="flex hire gap-12 items-center">
            <a
              href="mailto:samuelodili12@gmail.com"
              target="_blank"
              class="bg-white text-purple text-sm font-extrabold block px-5 rounded-[64px] py-3"
              >HIRE ME NOW</a
            >

            <p class="text-white text-[15px] px-8 max-[821px]:text-center">
              Hey there! I'm Samuel Odili, a Frontend Developer who loves <br />
              to build products that are user-friendly, engaging, and help
              <br />
              businesses and people grow.
            </p>
          </div>
        </div>

        <div data-aos="fade-left" data-aos-duration="1300" class="img-hide">
          <img
            src="../public/images/samuel-photo.png"
            class="w-[260px] ax-[821px]:hidden"
          />
        </div>
      </div>

      <div class="line2"></div>
    </main>

    <!-- ABOUT ME -->
    <div class="max-width mt-4" id="about">
      <div>
        <h3 class="text-[#62606F] font-extrabold text-5xl sub-head">
          ABOUT ME
        </h3>

        <div class="flex flex-col gap-1">
          <div
            data-aos="fade-right"
            data-aos-duration="1000"
            data-aos-once="true"
            class="flex flex-col"
          >
            <p class="text-white pt-8 text-xl">
              My journey as a front-end developer began with a curiosity about
              how the websites and apps I used were built. I wanted to
              understand the process behind their creation. As I delved deeper,
              I discovered a world where creativity meets logic—a space where a
              few lines of code could transform ideas into interactive
              experiences.
            </p>
          </div>

          <div
            data-aos="fade-right"
            data-aos-duration="1300"
            data-aos-once="true"
            class="flex flex-col"
          >
            <p class="text-white pt-8 text-xl">
              Fast forward to today, I’ve had the privilege of working with a
              startup, a medium-sized corporation, and even collaborating on
              projects that challenged me to think beyond conventional
              solutions.
            </p>
          </div>

          <div
            data-aos="fade-right"
            data-aos-duration="1600"
            data-aos-once="true"
            class="flex flex-col"
          >
            <p class="text-white pt-8 text-xl">
              These days, my focus is on building innovative, cost-effective
              products that empower people to leverage technology and innovation
              to enhance their lives, businesses, and communities.
            </p>
          </div>
        </div>
      </div>

      <div class="line3"></div>
    </div>

    <!-- PROJECTS -->
    <h3 class="text-[#62606F] font-extrabold text-5xl sub-head mt-8">
      Projects
    </h3>
    <div
      id="projects"
      class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-16 mt-8 md:mt-16 scroll-smooth"
    >
      <!-- PROJECT1 -->
      <div>
        <a href="https://cloud.bizbudd.ai/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-cloud.bizbudd.ai-1.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-cloud.bizbudd.ai-2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-cloud.bizbudd.ai-3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-cloud.bizbudd.ai-4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Bizbudd AI
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Tailwind
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">PHP</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Vue</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Typescript
          </p>
        </div>
      </div>

      <!-- PROJECT2 -->
      <div>
        <a href="https://app.iceleraite.io/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-app.iceleraite.io-1.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-app.iceleraite.io-2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-app.iceleraite.io-3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-app.iceleraite.io-4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Iceleraite
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Tailwind
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">PHP</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Vue</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Typescript
          </p>
        </div>
      </div>

      <!-- PROJECT3 -->
      <div>
        <a href="https://www.smartbloks.ai/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-smartbloks.ai-1.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-smartbloks.ai-2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-smartbloks.ai-3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-smartbloks.ai-4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Smartbloks Saas Page
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Tailwind
          </p>

          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Vue</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Astro</p>
        </div>
      </div>

      <!-- PROJECT4 -->
      <div>
        <a href="https://www.smartbloks.ai/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/smartbloks1.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/smartbloks2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/smartbloks3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/smartbloks4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/smartbloks5.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Smartbloks Saas Application
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Tailwind
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Typescript
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Vue</p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Astro</p>
        </div>
      </div>

      <!-- PROJECT5 -->
      <div>
        <a href="https://bizbudd.ai/partners//" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-bizbudd.ai-1.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-bizbudd.ai-2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-bizbudd.ai-3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-bizbudd.ai-4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Bizbudd-Landingpage
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Wordpress
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Elementor
          </p>
        </div>
      </div>

      <!-- PROJECT6 -->
      <!-- <div>
        <a href="https://help.smartbloks.ai/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-help.smartbloks.ai.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-help.smartbloks2.ai.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-help.smartbloks3.ai.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-help.smartbloks4.ai.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Smartbloks-help website
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Wordpress
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Elementor
          </p>
        </div>
      </div> -->

      <!-- PROJECT7 -->
      <div>
        <a href="https://verifiedhearing.com/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-verifiedhearing.com.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-verifiedhearing2.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-verifiedhearing3.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../public/images/Macbook-Air-verifiedhearing4.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Verifiedhearing
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Wordpress
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Elementor
          </p>
        </div>
      </div>
    </div>

    <!-- FOOTER -->
    <p
      class="flex items-center text-white justify-center gap-2 text-[16px] mt-36"
    >
      Designed & Built with
      <img src="../public/images/heart.svg" class="w-[20px] h-[20px]" /> by
      Samuel Odili
    </p>

    <div class="flex justify-center gap-3 mt-4">
      <a href="https://www.linkedin.com/in/odili-samuel/" target="_blank">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="currentColor"
        >
          <path
            d="M22.23 0H1.77C.79 0 0 .77 0 1.72v20.56C0 23.23.79 24 1.77 24h20.46c.98 0 1.77-.77 1.77-1.72V1.72C24 .77 23.21 0 22.23 0zM7.12 20.45H3.56V9h3.56v11.45zM5.34 7.44c-1.14 0-2.06-.92-2.06-2.06s.92-2.06 2.06-2.06 2.06.92 2.06 2.06-.92 2.06-2.06 2.06zm15.11 13.01h-3.56v-5.58c0-1.33-.03-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.95v5.67H9.34V9h3.41v1.56h.05c.47-.88 1.62-1.8 3.33-1.8 3.56 0 4.22 2.34 4.22 5.38v6.31z"
          />
        </svg>
      </a>

      <a href="https://github.com/0DILI" target="_blank">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="currentColor"
        >
          <path
            d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.44 9.8 8.21 11.39.6.11.82-.26.82-.58 0-.29-.01-1.05-.02-2.06-3.34.73-4.05-1.61-4.05-1.61-.55-1.4-1.34-1.77-1.34-1.77-1.09-.75.08-.74.08-.74 1.21.08 1.85 1.24 1.85 1.24 1.07 1.84 2.81 1.31 3.5 1 .11-.78.42-1.31.76-1.61-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.13-.3-.54-1.52.12-3.16 0 0 1.02-.33 3.34 1.23a11.64 11.64 0 0 1 3.04-.41c1.03.01 2.07.14 3.04.41 2.32-1.56 3.34-1.23 3.34-1.23.66 1.64.25 2.86.12 3.16.77.84 1.24 1.91 1.24 3.22 0 4.61-2.81 5.63-5.48 5.93.43.37.82 1.1.82 2.22 0 1.61-.01 2.9-.01 3.29 0 .32.22.7.83.58C20.56 21.8 24 17.3 24 12c0-6.63-5.37-12-12-12z"
          />
        </svg>
      </a>
    </div>
  </div>
</template>

<!-- <script setup>
import Navbar from './components/Navbar.vue';
</script> -->

<script>
import Navbar from "./components/Navbar.vue";
// Import Swiper Vue.js components
import { Swiper, SwiperSlide } from "swiper/vue";

// Import Swiper styles
import "swiper/css";

import "swiper/css/navigation";

import "./assets/main.css";

// import required modules
import { Navigation } from "swiper/modules";

export default {
  components: {
    Swiper,
    SwiperSlide,
    Navbar,
  },
  setup() {
    return {
      modules: [Navigation],
    };
  },
};
</script>

<style scoped>
/* .swiper {
  width: 600px;
  height: 300px;
} */

html {
  scroll-behavior: smooth;
}
</style>
