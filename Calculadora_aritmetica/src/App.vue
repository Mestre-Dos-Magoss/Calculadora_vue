<script setup>
  import { reactive } from 'vue';
  import HeaderCalc from './components/Header_Calc.vue';
  import DisplayCalc from './components/Display_Calc.vue';
  import Calculo from './components/Calculo.vue';

  const estado = reactive({
    a : 0,
    b : 0,
    operador:'+',
  })

  function somar(a,b){
    let aa = parseFloat(a);
    let bb = parseFloat(b);
    //Ele estava interpretanto como String e não como número
      return ( Math.max(aa+bb));
    
  }

  function subtrair(a,b){
    return ( a-b );
  }

  function multiplicar(a,b){
    return ( a*b );
  }

  function dividir(a,b){
    if(a == 0 && b ==0){
      return 'Não se divide por zero';
    }else{
      return (a/b);
    }
  }

  function selecionaOperacao(){
    const {operador} = estado;

    switch(operador){
      case '+':
        return somar(estado.a,estado.b);
      case '-':
        return subtrair(estado.a,estado.b);
      case '*':
        return multiplicar(estado.a,estado.b);
      case '/':
        return dividir(estado.a,estado.b);
    }
  }

</script>

<template>
  <div class="container">
    <div class="calculadora">
      <HeaderCalc/>
      <DisplayCalc :tipo-da-operacao="selecionaOperacao()"/>
      <Calculo :valor-a="evento => estado.a = evento.target.value" :valor-b="evento => estado.b = evento.target.value" :seleciona-operador="evento => estado.operador = evento.target.value"/>
    </div>
  </div>
</template>

<style scoped>
   template{
    background-color: #000000;
   }
  .container{
    max-width:100%;
    width:960px;
    margin:0 auto;

    .calculadora{
      background-color: rgb(86, 140, 164) ;
      display:block;
      max-width:100%;
      width:520px;
      margin:20px auto 0;
      border:3px solid black;
      border-radius:15px;
    }
  }
</style>