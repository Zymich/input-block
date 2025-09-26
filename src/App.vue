<template>
  <div className="container">
    <div className="block">
      <input type="text" v-model="userName" placeholder="Имя">
      <input type="password" v-model="userPassword" placeholder="Пароль">
      <input type="email" v-model="userEmail" placeholder="Почта">
      <p className="error">{{error}}</p>
      <button @click="sendData()">Отправить</button>
    </div>
    <div v-if="users.length == 0" className="user"> <d>У вас нет пользователей</d> </div>
    <User v-for="(el, index) in users" :key="index" :user="el"  :index="index" :deleteUser="deleteUser"/>
  </div>
 

</template>

<script>  
import User from "./components/User.vue";
export default {
  components: { User },
  data(){
    return {
      users: [],
      error: "",
      userName: '',
      userPassword: '',
      userEmail: '',
    }
  },
  
  methods: {
    sendData() {
      if (this.userName == '') {
        this.error = "Имя не введено";
        return;
      }
      if (this.userPassword == '') {
        this.error = "Пароль не введен";
        return;
      }
      if (this.userEmail == '') {
        this.error = "Почта не введена";
        return;
      }

      this.error = "";

      this.users.push({
        name: this.userName,
        pass: this.userPassword,
        email: this.userEmail,
      })

    },
    deleteUser(index) {
      this.users.splice(index, 1);
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
}
p {
  margin-top: 20px;
  font-size: 20px;
  color: honeydew; 
}
input {
  margin-top: 20px;
  border-radius: 10px;
  font-size: 30px;
  border: none;
  outline: none;
  padding: 10px;
}
button {
  padding: 10px 40px;
  margin-top: 20px; 
  background: greenyellow;
  color: green;
  border: none;
  border-radius: 10px;
  font-size: 30px;
  box-shadow: 0 5px 0 #006400;
}
button:hover {
  background: #006400;
  box-shadow: none;
  position: relative;
  top: 5px;
  color: greenyellow;
} 
.container {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.block {
  margin-top: 20px;
  width: 500px;
  height: 500px;
  border-radius: 30px;
  background: slategray;
  flex-direction: column;
  display: flex;
  justify-content: center;
  align-items: center;
}
.user {
  margin-top: 20px; 
  background: slategray;
  width: 500px;
  padding: 30px;
  border-radius: 20px;
}
.user h3 {
  color: white;
  font-size: 30px;
  padding-bottom: 10px;
}
.user d {
  color: white;
  font-size: 30px;
}
</style>