<template>
  <div class="w-full overflow-hidden  pt-4 text-lg"> 
    <!-- bg-[#f6f1e9] -->
    <div
      class="flex items-center text-xl font-extrabold text-[#CC252C] whitespace-nowrap animate-marquee"
    >
    <p class="flex items-center space-x-3 mr-3  bg-[#CC252C] rotate-2 p-3 shadow-md">
        <!-- <v-icon color="#f6f1e9">mdi-paw</v-icon> -->
        <span class="text-[#f6f1e9]">ATTENTION</span>
      </p>
      <p class="flex items-center space-x-3 mr-12  bg-[#CC252C] -rotate-12 p-3 shadow-md">
        <!-- <v-icon color="#f6f1e9">mdi-paw</v-icon> -->
        <span class="text-[#f6f1e9]">WARNING</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-paw</v-icon>
        <span>PET FRIENDLY</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-coffee</v-icon>
        <span>MATCHA LATTE</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-moon-waning-crescent</v-icon>
        <span>NIGHT PERSON</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-emoticon-sad</v-icon>
        <span>DEPRESSED</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-cupcake</v-icon>
        <span>CHEESECAKE</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-brain</v-icon>
        <span>FOCUS MODE</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-gamepad-variant</v-icon>
        <span>GAME</span>
      </p>
      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C">mdi-candycane</v-icon>
        <span>CHRISTMAS</span>
      </p>

      <p class="flex items-center space-x-3 mr-12">
        <v-icon color="#CC252C ">mdi-creation</v-icon>
        <span class="underline">อยากทำ PALLARAX สวย ๆ แต่เอาแค่ marquee ไปก่อน!!! STILL DEBUG MY LIFE!!! </span>
      </p>
    </div>
  </div>
</template>

<script>
export default {};
</script>

<style>
@keyframes marquee {
  0% {
    transform: translateX(100%);
  }
  100% {
    transform: translateX(-100%);
  }
}

.animate-marquee {
  display: inline-flex;
  animation: marquee 40s linear infinite;
}
</style>
