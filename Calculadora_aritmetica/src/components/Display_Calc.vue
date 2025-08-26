<script setup>
    const props = defineProps(['tipoDaOperacao'])
</script>

<template>
    <div class="calculadora_display">
        <h1>{{ props.tipoDaOperacao }}</h1>
    </div>
</template>

<style scoped>
        .calculadora_display{
        max-width:96%;
        height:7em;
        margin:10px auto 70px;
        border:2px solid black;
        border-radius: 15px;
        background-color:#DDD;
        color:black;

    h1{
        font-size:3em;
        }
    }
</style>