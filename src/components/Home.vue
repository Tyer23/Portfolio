<template>
   <div class="container">
      <div class="left">
         <h1 class="mt-0">Hi, I'm <span class="name">Tyler Luc.</span></h1>
         <p>A Bachelor of Computer Science graduate from Swinburne University of Technology, full of curiosity and creativity, and keen to build innovative technologies.</p>

         <div class="cta">
             <router-link to="/projects" class="cta-btn cta-style">Featured projects</router-link>

             <a href="Tyler Luc - CV.pdf" target="_blank" rel="noopener noreferrer" class="cta-btn cta-resume">View resume</a>
         </div>
      </div>
     
      <div class="right">
         <img src="../assets/home.jpg" alt="Welcome" />
      </div>
   </div>

   <div class="about">
      <h2 class="mt-0">About Me</h2>
      <p>Hi, I'm Tyler. I studied Computer Science at Swinburne University of Technology, majoring in Internet of Things and Artificial Intelligence, 
         and I enjoy using technology to solve real-life problems. I like building websites with tools such as Vue.js and Node.js, and I had the privilege 
         of being part of the finalist team in two hackathons, working on ideas to improve hospital workflow and protect children online.</p>
         
      <p>Outside of tech, I've been developing strong teamwork, problem-solving, and communication skills during my time working as a team member 
         at Grill'd. I'm now looking for a full-time tech role, where I can put my skills into practice and keep growing professionally.</p>
   </div>
</template>

<script>
    export default {
        name: 'Home'
    }
</script>

<style scoped>
    .container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 50px;
      max-width: 1100px;
      margin: 0px auto 60px;
      padding: 20px;
    }

    .left {
      flex: 1;
      text-align: left;
    }

    .left h1 {
      font-size: 2.5em;
      font-family: 'Manrope', Arial, Helvetica, sans-serif;
      color: #14235a;
      font-weight: bold;
      margin-bottom: 20px;
    }

    .left h1 .name {
      color: #e8321f;
    }

    .left p {
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.7;
      font-size: 1.25em;
    }

    /* CTA buttons */
    .cta {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 28px;
    }

    .cta-btn {
      display: inline-block;
      padding: 12px 24px;
      border: 2px solid #14235a;
      border-radius: 8px;
      font-family: Arial, Helvetica, sans-serif;
      font-size: 1.05rem;
      font-weight: 600;
      line-height: 1.4;
      text-decoration: none;
      cursor: pointer;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .cta-style {
      background: #14235a;
      color: #ffffff;
    }

    .cta-style:hover {
      background: #e8321f;
      border-color: #e8321f;
      color: #ffffff;
    }

    .cta-option {
      background: transparent;
      color: #14235a;
    }

    .touch:hover .cta-option,
    .touch:focus-within .cta-option {
      background: #ffffff;
      border-color: #14235a;
    }

    .cta-resume {
      background: transparent;
      color: #14235a;
    }

    .cta-resume:hover {
      background: #14235a;
      color: #ffffff;
    }
    
    .right {
      flex: 0 0 360px;
    }

    .right img {
      display: block;
      width: 100%;
      max-width: 360px;
      height: auto;
      border-radius: 12px;
      object-fit: cover;
    }

    .about {
      max-width: 1100px;
      margin: 0 auto 60px;
      padding: 20px;
      text-align: left;
    }

    .about h2 {
      font-family: Arial, Helvetica, sans-serif;
      font-size: 2.5em;
      font-weight: bold;
      margin-bottom: 20px;
      text-align: center;
    }

    .about p {
      font-family: Arial, Helvetica, sans-serif;
      font-size: 1.25em;
      line-height: 1.8;
      color: #444;
      text-align: justify;
    }

    /* Phone screen styles */
    @media (max-width: 767px) {
      .container {
         flex-direction: column;
         gap: 30px;
      }

      .left, .right {
         flex: none;
         max-width: 100%;
      }

      .right img {
         max-width: 100%;
         height: auto;
      }
    }
</style>



