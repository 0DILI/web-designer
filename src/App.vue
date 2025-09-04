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
              Web-designer <br />
            </span>
            <span
              class="text-purple min-[821px]:hidden max-[821px]:block font-extrabold"
            >
              Web-designer</span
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

            <!-- <p class="text-white text-[15px] px-8 max-[821px]:text-center">
              Hey there! I'm Samuel Odili, a Web Designer specializing in<br />
              high-converting websites and funnels
            </p> -->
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
          <div></div>

          <div
            data-aos="fade-right"
            data-aos-duration="1000"
            data-aos-once="true"
            class="flex flex-col"
          >
            <p class="text-white pt-8 text-xl">
              I design and build websites, landing pages, and sales funnels that
              actually convert. With over 5 years of experience helping SaaS
              brands and businesses grow online, I focus on simple, clean
              design, clear messaging, and proven CRO strategies to turn ideas
              into real results.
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
        <a href="https://magicpodsai.com/partners/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-magicpodsai.com.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-magicpodsai.com (1).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-magicpodsai.com (2).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-magicpodsai.com (3).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Magicpods
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Html</p>

          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Css/Tailwind
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">Gsap</p>
        </div>
      </div>

      <!-- PROJECT2 -->
      <div>
        <a href="https://aisitex.com/jv/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-aisitex.com.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-aisitex.com (1).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-aisitex.com (2).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-aisitex.com (3).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">AIsitex</h4>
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

      <!-- PROJECT3 -->
      <div>
        <a href="https://ailogosuite.com/fe-v1/" target="_blank">
          <div class="flex items-center justify-center">
            <swiper :navigation="true" :modules="modules" class="mySwiper">
              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-ailogosuite.com.png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-ailogosuite.com (1).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-ailogosuite.com (2).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>

              <swiper-slide>
                <img
                  src="../src/assets/Macbook-Air-ailogosuite.com (3).png"
                  alt=""
                  class="p-4 test"
                />
              </swiper-slide>
            </swiper>
          </div>
        </a>
        <span class="px-10 max-[401px]:px-1 block">
          <h4 class="text-[21px] text-white font-bold text-center">
            Ai-logo suite
          </h4>
        </span>
        <div class="flex flex-wrap justify-center gap-3 mt-3">
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            Wordpress
          </p>
          <p class="bg-[#62606F] text-white rounded-full text-sm px-4">
            optimize press
          </p>
        </div>
      </div>

      <!-- PROJECT4 -->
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
  </div>
</template>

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
