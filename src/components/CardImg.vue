<template>
  <div>
    <v-row>
      <v-col cols="3" v-for="(item, index) in items" :key="index">
        <div  class="border-[3px] border-[#CC252C] shadow-lg bg-white">
          <v-img 
            :src="item.imglink" 
            height="200"
            cover
          ></v-img>

          <v-card-title class="border-t-[3px] border-[#CC252C] ">
            {{ item.message }}
          </v-card-title>
        </div>
      </v-col>
    </v-row>

    
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [
        { message: "My Job Interview", imglink: require("../assets/job.jpg") },
        { message: "My stupid cat", imglink: require("../assets/cat.jpg") },
        { message: "I HATE SE", imglink: require("../assets/rm.jpg") },
        { message: "Favorite Color", imglink: "https://cdn.sanity.io/images/599r6htc/regionalized/873a95584a94239a4eff0f3a7e32db9412a53671-1440x810.png?w=1440&h=810&q=75&fit=max&auto=format"},
      ],
    };
  },
  methods: {
    callAlertParam(msg) {
      alert(msg);
    },
  },
};
</script>
