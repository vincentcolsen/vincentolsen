<template>
  <section class="projects">
    <h2>Projects</h2>
    <ul class="project-list">
      <li v-for="project in projects" :key="project.href" class="project">
        <h3>
          <a :href="project.href">
            {{ project.name }}
            <ArrowLinkIcon class="link-icon" />
          </a>
        </h3>
        <p>{{ project.description }}</p>
      </li>
    </ul>
  </section>
</template>

<script setup>
import ArrowLinkIcon from '@/components/ArrowLinkIcon.vue'

defineProps({
  projects: {
    type: Array,
    required: true,
  },
})
</script>

<style scoped>
.projects {
  margin-bottom: 55px;
}

.project-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.project h3 {
  margin-bottom: 0;
}

.project p {
  margin-top: 4px;
}

.project a {
  color: var(--color-link);
  text-decoration: none;
}

.project a:hover {
  text-decoration: underline;
}

.link-icon {
  margin-left: 0.5rem;
  vertical-align: -2px;
}
</style>
