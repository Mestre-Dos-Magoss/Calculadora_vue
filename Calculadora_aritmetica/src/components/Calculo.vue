<script setup>

const props = defineProps(['valorA','valorB','selecionaOperador'])
</script>

<template>
    <div class="calculadora_calc">
        <input @change="props.valorA" required>
        <select @change="props.selecionaOperador">
            <option value="+">+</option>
            <option value="-">-</option>
            <option value="*">*</option>
            <option value="/">/</option>
        </select>
        <input @change="props.valorB" required>
    </div>
</template>

<style scoped>
.calculadora_calc {
    input {
        display: block;
        width: 96%;
        padding-bottom: 10px;
        margin: 0 auto;
        border-radius: 15px;
        border: 2px solid rgb(202, 149, 26);
        font-size: 4em;
    }

    input:last-child {
        margin-bottom: 50px;
    }

    select {
        display: block;
        margin: 20px auto 20px;
        font-size: 4em;
        /* background-color: black; */
        color: rgb(202, 149, 26);
    }

    option {
        background-color: black;
        color: rgb(202, 149, 26);
    }
}
</style>