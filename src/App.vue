<template>
   <div class="app">
      <nav class="navbar navbar-expand">
         <div class="container">
              <ul class="navbar-nav nav-brand">
                 <li class="nav-item">
                   <router-link to="/" class="nav-link brand">Tyler Luc</router-link>
                 </li>
              </ul>

              <button type="button" class="menu-btn" :aria-expanded="menuOpen" aria-controls="main-menu" :aria-label="menuOpen ? 'Close menu' : 'Open menu'" @click="menuOpen = !menuOpen">
                 <span></span>
                 <span></span>
                 <span></span>
              </button>

              <ul id="main-menu" class="navbar-nav main-menu" :class="{ open: menuOpen }">
                  <li class="nav-item">
                     <router-link to="/" class="nav-link nav-effect">Home</router-link>
                  </li>
                  <li class="nav-item">
                     <router-link to="/experiences" class="nav-link nav-effect">Experiences</router-link>
                  </li>
                  <li class="nav-item">
                     <router-link to="/projects" class="nav-link nav-effect">Projects</router-link>
                  </li>
                  <li class="nav-item">
                     <router-link to="/contact" class="nav-link nav-effect">Contact me</router-link>
                  </li>
              </ul>
         </div>
      </nav>

      <main class="page-content container">
         <RouterView v-slot="{ Component, route }">
             <Transition name="page" appear>
                <div :key="route.fullPath" class="page-wrapper">
                  <component :is="Component" />
                </div>
             </Transition>
         </RouterView>
      </main>
   </div>

   <footer class="foot">
      <div class="container">
         <div class="foot-top">
             <ul class="foot-col">
                <li><router-link to="/">Home</router-link></li>
                <li><router-link to="/experiences">Experiences</router-link></li>
                <li><router-link to="/projects">Projects</router-link></li>
             </ul>

             <ul class="foot-col">
                <li><router-link to="/contact">Contact</router-link></li>
                <li><a href="Tyler Luc - CV.pdf" target="_blank" rel="noopener noreferrer">Resume</a></li>
             </ul>

             <div class="foot-icons">
                <a href="https://linkedin.com/in/tyler-luc-25a94029b" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn">
                  <i class="fa-brands fa-linkedin-in"></i>
                </a>
                <a href="https://github.com/Tyer23" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
                  <i class="fa-brands fa-github"></i>
                </a>
                <a href="mailto:tylerluc08@gmail.com" aria-label="Email">
                  <i class="fa-brands fa-google"></i>
                </a>
             </div>
         </div>

         <p class="foot-copy">Designed by Tyler Luc.</p>
      </div>
   </footer>
</template>

<script setup>
   import { ref, watch } from 'vue'
   import { useRoute } from 'vue-router'

   const route = useRoute()
   const menuOpen = ref(false)

   watch(
      () => route.fullPath,
      () => {
         menuOpen.value = false
      }
   )
</script>

<style>
   .page-content {
      padding-top: 80px; 
      min-height: 150vh;
   }

   .page-wrapper {
      width: 100%;
   }

   /* Navbar transition */
   @keyframes slideDown {
      from {
        opacity: 0;
        transform: translateY(-50px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
   }

   .navbar-animation {
      animation: slideDown 0.8s ease-out both;
   }

   /* Navbar text */
   .brand {
      font-size: 1.5rem;
      font-weight: 800;
      color: #1e293b;
      text-decoration: none;
   }
   
   .nav-effect {
      color: #003366 !important;
      font-size: 18px;
      font-weight: 500;
      transition: border-color 0.3s ease, background-color 0.3s ease, color 0.3s ease;
      font-family: Arial, Helvetica, sans-serif;
      text-decoration: none;
      border: 2px solid transparent;
      border-radius: 8px;
      padding: 8px 14px;
   }

   /* Hover effect */
   .nav-effect:hover {
      color: #003366 !important;
      background-color: #ffffff;
      border-color: #003366;
   }

   /* Highlight the current page */
   .nav-effect.router-link-active {
      color: #003366 !important;
      border-color: #003366;
      font-weight: 700;
   }

   /* Page transition */
   .page-enter-active,
   .page-appear-active {
      transition: opacity 0.7s ease, transform 0.7s ease;
   }

   .page-enter-from,
   .page-appear-from {
      opacity: 0;
      transform: translateY(60px);
   }

   .page-leave-active {
      transition: none;
   }

   /* Navbar layout */
   .app .navbar .container,
   .app .navbar .navbar-nav {
      flex-wrap: wrap;
   }

   .app .navbar .navbar-nav {
      gap: 4px;
   }

   .app .navbar .navbar-nav .nav-effect {
      padding: 8px 14px;
   }

   /* Menu icon to be hidden on ipad or laptop */
   .menu-btn {
      display: none;
   }

   /* Phone menu */
   @media (max-width: 767px) {
      .menu-btn {
         display: flex;
         flex-direction: column;
         align-items: center;
         justify-content: center;
         gap: 5px;
         width: 46px;
         height: 46px;
         padding: 0;
         border: 2px solid #003366;
         border-radius: 8px;
         background: transparent;
      }

      .menu-btn span {
         width: 22px;
         height: 3px;
         border-radius: 2px;
         background: #003366;
      }

      .app .navbar .main-menu {
         display: none;
      }

      .app .navbar .main-menu.open {
         display: flex;
         flex-direction: column;
         gap: 4px;
         position: absolute;
         top: 100%;
         left: 12px;
         right: 12px;
         z-index: 20;
         padding: 10px;
         border: 2px solid #003366;
         border-radius: 12px;
         background: #ffffff;
      }

      .app .navbar .main-menu .nav-effect {
         padding: 12px 14px;
         font-size: 18px;
      }

      .page-content {
         padding-top: 24px;
      } 
   }

   /* Footer */
   .foot {
      margin-top: 60px;
      padding: 36px 0 20px;
      background: #c9281a;
      color: #ffffff;
      font-family: Arial, Helvetica, sans-serif;
   }

   .foot-top {
      display: grid;
      grid-template-columns: 1fr 1fr 2fr;
      gap: 32px;
      max-width: 1000px;
      margin: 0 auto;
   }

   .foot-col {
      margin: 0;
      padding: 0;
      list-style: none;
   }

   .foot-col li {
      margin-bottom: 14px;
   }

   .foot a {
      color: #ffffff;
      font-weight: 700;
      text-decoration: none;
   }

   .foot .foot-col a:hover {
      text-decoration: underline;
      text-underline-offset: 4px;
   }

   .foot-icons {
      display: flex;
      align-items: flex-start;
      gap: 28px;
   }

   .foot-icons a {
      font-size: 20px;
      line-height: 1.2;
      transition: transform 0.2s ease;
   }

   .foot-icons a:hover {
      transform: translateY(-3px);
   }

   .foot-copy {
      margin: 48px 0 0;
      font-size: 0.9rem;
      text-align: center;
   }

   @media (max-width: 575px) {
      .foot-top {
         grid-template-columns: 1fr 1fr;
      }

      .foot-icons {
         grid-column: 1 / -1;
      }
   }
</style>

