<template>
  <v-container>
    <div>
      <div class="w-full -rotate-6 b">
        <p
          class="text-abt w-96 flex justify-center items-center text-7xl font-extrabold border-[#CC252C] text-[#CC252C] border-[3px] bg-[#f6f1e9] shadow-lg"
        >
          K-H-I-N-G
        </p>
      </div>
      <div
        class="about flex justify-center items-center bg-white mx-5 border-[#CC252C] border-[3px] shadow-md"
      >
        <div class="about-desc flex flex-col justify-around mx-8 mt-3">
          <p class="text-2xl text-[#CC252C] font-medium">
            Hi there! My name is Jutapon Chaiyakhun. I'm 23 years old
          </p>
          <p class="text-2xl text-[#CC252C] font-medium">
            and graduated in Computer Science from the College of Computing,
            Khon Kaen University (มอขอไข่)
          </p>
          <p class="text-xl text-[#CC252C]">
            <strong>Hobbie:</strong> Living on gay vibes, soft playlists and little collections
            of makeup boxes
          </p>
          <p class="text-xl text-[#CC252C]">
            <strong>Likes:</strong> My stupido cat, Party (but I have 200 in my wallet), Makup
            and Sweet
          </p>
          <p class="text-xl text-[#CC252C]">
            <strong>Dislike:</strong> Monday, Donut, Work 
          </p>
        </div>
        <div class="about-img bg-white border-[3px] border-[#CC252C] rotate-6">
          <v-img class="m-5" width="350" src="../assets/yellow.jpg"></v-img>
          <v-card-title primary-title > Certified Problem™ </v-card-title>
        </div>
      </div>
    </div>
  </v-container>
</template>

<script>
export default {};
</script>

<style>
.text-abt {
  -webkit-text-stroke: 2px;
}
</style>