<template>
  <div class="video-container">
    <h2>Meu Vídeo Favorito</h2>
    <iframe 
      width="560" 
      height="315" 
      src="https://www.youtube.com/embed/7gCo-MmMbYw" 
      title="YouTube video player" 
      frameborder="0" 
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
      allowfullscreen>
    </iframe>
  </div>
</template>

<script>
export default {
  name: 'VideoComponent'
}
</script>

<style scoped>
.video-container {
  text-align: center;
  margin: 20px 0;
}
</style>