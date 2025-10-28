<script setup>

import SuperHeroCards from "./HarryPotterCards.vue";


</script>


<template>
    <Suspense>
      <template #default>
        <SuperHeroCards />
      </template>
      <template #fallback>
       <div class="cards spinner">
       <n-spin size="large" />

       </div>
        <div>
          <p>loading..</p>
        </div>
      </template>
    </Suspense>
</template>