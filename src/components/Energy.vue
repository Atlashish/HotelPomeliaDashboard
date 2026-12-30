<script setup>

import { fetchAPI } from '../main';
import Singlequad from './Singlequad.vue';

import { ref } from 'vue';

const urlAPI = '/solar-panels.json' // Sample data: the original course API is no longer online
const powerProduction = ref(0);
const monthEnergy = ref(0);
const todayEnergy = ref(0);
const leftTimeEnergy = ref(0);

function energyData(data) {
    powerProduction.value = data['power-production'];
    monthEnergy.value = data['month-energy'];
    todayEnergy.value = data['today-energy'];
    leftTimeEnergy.value = data['left-time-energy'];
}

fetchAPI(urlAPI, energyData);


</script>

<template> 
    <Singlequad :title="'Power Production'" :value="powerProduction" unit="kW"/>
    <Singlequad :title="'Month Energy'" :value="monthEnergy" unit="kWh"/>
    <Singlequad :title="'Today Energy'" :value="todayEnergy" unit="kWh"/>
    <Singlequad :title="'Left Time Energy'" :value="leftTimeEnergy" unit="kWh"/>
</template>

<style scoped></style>