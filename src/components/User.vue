
<template>
  <div className="user">
    <h3>{{user.name}}</h3>
    <d>{{user.email}} - <d>{{user.pass}}</d> </d>
    <button @click="deleteUser(index)">Удалить</button>
  </div>
</template>

<script>
export default {
  props: {
    user: {
      type: Object,
      required: true
    },
    index: {
      type: Number,
      required: true
    },
    deleteUser: {
      type: Function,
      required: true
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
}
  .user h3 {
    color: white;
    font-size: 30px;
  }
  .user d {
    color: white;
    font-size: 30px;
  }
  button {
    border: 0;
    border-radius: 5px;
    outline: none;
    padding: 10px 15px;
    background: #d66c75;
    color: #7f1629;
    font-weight: bold;  
    cursor: pointer;  
    transition: transform 500ms ease;
    float: right;
  }
  button:hover {  
    transform: translateY(-5px);
  }
</style>