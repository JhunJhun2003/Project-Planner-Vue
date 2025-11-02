<template>
  <div class="home">
    <h1>Home</h1>
    <FilterNav @filterValue="current = $event" :current="current"></FilterNav>
    <div v-for="project in filteredProjects" :key="project.id">
      <SingleProject
        :project="project"
        @delete="deleteProject"
        @complete="ccompleteProject"
      ></SingleProject>
    </div>
  </div>
</template>

<script>
import FilterNav from '../components/FilterNav'
import SingleProject from "../components/SingleProject";
export default {
  name: "HomeView",
  components: {
    FilterNav,
    SingleProject,
  },
  data() {
    return {
      projects: [],
      current:'all',
    };
  },
  computed:{
    filteredProjects(){
      if(this.current == 'complete'){
        return this.projects.filter((p)=>{
          return p.complete;
        });
      }
      if(this.current == 'ongoing'){
        return this.projects.filter((p)=>{
          return !p.complete;
        });
      }
      return this.projects;
    }
  },
  methods: {
    deleteProject(id) {
      this.projects = this.projects.filter((project) => {
        return project.id != id;
      });
    },
    ccompleteProject(id){
      let findProject = this.projects.find(project=>{
         return project.id == id;
      });
      findProject.complete =! findProject.complete;
    }
  },
  mounted() {
    fetch("http://localhost:3000/projects")
      .then((response) => {
        return response.json();
      })
      .then((datas) => {
        this.projects = datas;
      })
      .catch(() => {});
  },
};
</script>
