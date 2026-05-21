<template>
  <el-form :model="param" :label-position="right" label-width="100px">
    <el-form-item>
      <el-input v-model.trim="param.UserName" placeholder="请输入账号">
      </el-input>
    </el-form-item>
    <el-form-item>
      <el-input type="password" placeholder="请输入密码" show-password v-model.trim="param.Password">
      </el-input>
    </el-form-item>
    <div>
      <el-button style="
          font-size: 14px;
          font-weight: bold;
          margin-left: 30px;
          background-image: linear-gradient(to right, #5c8bdf, #bcd1f6);
          color: #fff;
          width: 300px;
        " @click="submitForm()">登录</el-button>
    </div>
  </el-form>
</template>

<script>
  export default {
    data() {
      return {
        param: {
          UserName: '',
          Password: '',
        },
      }
    },
    methods: {
      submitForm() {
        this.denlu = {
          UserName: this.param.UserName,
          Password: this.param.Password,
        };
        if (this.param.UserName === "admin" && this.param.Password === "qweasd") {
          this.$message({
            message: '恭喜你，登陆成功',
            type: 'success'
          });
          window.sessionStorage.setItem('userInfo', 1)
          this.$router.push("/about");
        } else {
          this.$message.error("登录失败");
        }
      },
    },
  }
</script>