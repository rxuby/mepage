<template >
  <v-container class="w-full flex flex-col items-center justify-center h-screen relative">
    <board-warn-vue class="absolute top-0"/>
     <img 
      src="@/assets/mypic.jpg" 
      alt="mypic" 
      class="absolute top-48 right-[470px] w-40 h-40 object-cover z-0"
    />
    <aboutme />
    <text-fix class="absolute left-[340px]"/>
    <board-review class="absolute left-3 bottom-80 z-40"/>
    <board-text class="absolute right-[630px] bottom-[60px] z-40"/>
    <card-img class="mt-5"/>
  </v-container>
</template>

<script>
import Aboutme from "../components/AboutBox.vue";
import CardImg from "../components/CardImg.vue";
import BoardReview from "../components/BoardReview.vue"
import TextFix from "../components/TextFix.vue"
import BoardText from '@/components/BoardText.vue';
import BoardWarnVue from '@/components/BoardWarn.vue';



export default {
  name: "Home",

  components: {
    Aboutme,
    CardImg,
    BoardReview,
    TextFix,
    BoardText,
    BoardWarnVue
  },
};
</script>

<style>

</style>
