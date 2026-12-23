<template>
    <div class="container">
        <div class="left">
          <h1 class="mt-0">Projects</h1>
          <p>Websites I've designed and built</p>
        </div>
     
        <div class="right">
          <img src="../assets/project.jpg" alt="" />
        </div>
    </div>

    <div class="row g-4">
        <div v-for="project in allProjects" :key="project.id" class="col-md-6">
            <!-- Make cards for each projects -->
            <div class="card h-100">
                <img class="card-img-top" :src="imageUrl(project.image)" :alt="`${project.title}`" loading="lazy" />
                <h2 class="fw-bold">{{ project.title }}</h2>
                <p>{{ project.content }}</p>
                <a :href="project.link" target="_blank" rel="noopener noreferrer" class="button">View Project</a>
            </div>
        </div>
    </div>
 </template>

<script>
   import allProjects from '../../public/projects.json'

   export default {
      name: 'Projects',

      data() {
         return {
           allProjects
         }
      },

      methods: {
         imageUrl(path) {
            return import.meta.env.BASE_URL + path
         }
      }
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
      font-family: Arial, Helvetica, sans-serif;
      color: rgb(255, 0, 0);
      font-weight: bold;
      margin-bottom: 20px;
    }

    .left p {
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.7;
      font-size: 1.25em;
    }

    .right {
      flex: 0 0 500px;
    }

    .right img {
      display: block;
      width: 100%;
      max-width: 500px;
      height: auto;
      border-radius: 12px;
      object-fit: cover;
    }

    .card {
      display: flex;
      flex-direction: column;
      padding: 25px;
      border: 1px solid #d5dce5;
      border-radius: 12px;
      background: #f8fbff;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.05);
    }

    .card-img-top {
      display: block;
      width: 100%;
      aspect-ratio: 16 / 10;
      margin-bottom: 20px;
      border: 1px solid #d5dce5;
      border-radius: 8px;
      object-fit: cover;
      object-position: top;
    }

    .card h2 {
      margin-top: 0;
      color: #213547;
      font-size: 1.4rem;
      font-family: Arial, Helvetica, sans-serif;
      text-align: center;
    }

    .card p {
      flex-grow: 1;
      color: #44546a;
      line-height: 1.7;
      font-family: Arial, Helvetica, sans-serif;
      text-align: justify;
    }

    .button {
      display: inline-block;
      align-self: center;
      margin-top: 15px;
      padding: 10px 18px;
      border-radius: 6px;
      background: #2878c8;
      color: white;
      text-decoration: none;
      font-weight: 600;
      font-family: Arial, Helvetica, sans-serif;
    }

    .button:hover {
       background: #1c5e9e; 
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
