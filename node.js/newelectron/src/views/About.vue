<template>
  <el-button @click="login(1)">新增</el-button>
  <el-button type="primary" style="margin-left: 16px" @click="drawer = true">
    目标路线
  </el-button>
  <el-table :data="tableData" style="width: 100%;" border>
    <el-table-column prop="id" label="ID" width="280" />
    <el-table-column prop="date" label="日期" width="280" />
    <el-table-column prop="scheduleOf" label="计划" />
    <el-table-column prop="completion" label="是否完成" width="100">
      <template #default="scope">
        <el-tag :type="scope.row.completion === '是' ? 'success' : ''" disable-transitions>{{ scope.row.completion }}
        </el-tag>
      </template>
    </el-table-column>
    <el-table-column label="操作">
      <template #default="scope">
        <el-button @click="handleEdit(scope.$index, scope.row,2)">编辑</el-button>
        <el-button @click="handleDelete(scope.$index, scope.row)">删除</el-button>
      </template>
    </el-table-column>
  </el-table>
  <el-pagination background layout="prev, pager, next" @current-change="handleCurrentChange" :total="1000">
  </el-pagination>
  <el-dialog title="提示" v-model="dialogVisible" width="30%">
    <template #footer>
      <span class="dialog-footer">
        <el-form :label-position="right" label-width="80px" :model="formLabelAlign">
          <el-form-item label="id">
            <el-input v-model.number="formLabelAlign.id"></el-input>
          </el-form-item>
          <el-form-item label="日期">
            <el-col :span="11">
              <el-time-select v-model="formLabelAlign.startTime" placeholder="起始时间" start="08:30" step="00:15"
                end="18:30" @change="newtime">
              </el-time-select>
            </el-col>
            <el-col :span="2"><span>-</span></el-col>
            <el-col :span="11">
              <el-time-select v-model="formLabelAlign.endTime" :min-time="startTime" placeholder="结束时间" start="08:30"
                step="00:15" end="18:30" @change="newtime">
              </el-time-select>
            </el-col>
          </el-form-item>
          <el-form-item label="计划">
            <el-input v-model="formLabelAlign.scheduleOf"></el-input>
          </el-form-item>
          <el-form-item label="是否完成">
            <el-input v-model="formLabelAlign.completion"></el-input>
          </el-form-item>
        </el-form>
        <el-button type="primary" @click="loginone" v-if="show===1">新增</el-button>
        <el-button type="primary" @click="logintwo" v-if="show===2">编辑</el-button>
        <el-button @click="dialogVisible=false">取消</el-button>
      </span>
    </template>
  </el-dialog>
  <el-drawer v-model="drawer" title="I am the title" :direction="direction" >
    <h1>1、健康：</h1>
    <span>1、吃早餐2、锻炼3、作息</span>
    <h1>2、家庭：</h1>
    <span>1、两天一联系2、少发脾气3、做家务</span>
    <h1>3、创业：</h1>
    <span>1、赚钱2、了解行业</span>
    <h1>4、人脉：</h1>
    <span>1、每周联系2、每月聚会</span>
    <h1>5、技能：</h1>
    <span>1、前端2、背题</span>
    <h1>6、口才：</h1>
    <span>1、每周一小时锻炼</span>
  </el-drawer>
</template>

<script lang="ts">
  import { defineComponent, ref } from 'vue'
  import { ElMessageBox } from 'element-plus'
  import axios from 'axios';
  export default defineComponent({
    setup() {
      const drawer = ref(false)
      const direction = ref('rtl')
      return {
        drawer,
        direction,
      }
    },





    data() {
      return {
        show: 1,
        startTime: '',
        endTime: '',
        dialogVisible: false,
        formLabelAlign: {
          endTime:'',
          startTime:'',
          date:'',
          id:'',
          completion:'',
          scheduleOf:''
        },
        tableData: [

        ],
      }
    },
    created() {
      this.parger()
    },
    methods: {
      handleCurrentChange() {
        // console.log(val);
      },
      newtime() {
        this.formLabelAlign.startTime
        this.formLabelAlign.endTime
        let nowDate = new Date();
        let date = {
          year: nowDate.getFullYear(),
          month: nowDate.getMonth() + 1,
          date: nowDate.getDate(),
        }
        this.formLabelAlign.date = date.year + '年' + date.month + '月' + date.date + '日' + '/' + this.formLabelAlign.startTime + '-' + this.formLabelAlign.endTime
      },
      parger() {
        axios.post("http://192.168.1.37:3000/users/scheduleOf",).then((response) => {
          this.tableData = response.data.result.reverse()
        })
      },
      // login(val) {
      //   this.formLabelAlign.id = this.tableData[0].id + 1
      //   this.show = val
      //   this.dialogVisible = true
      // },
      loginone() {
        let nowDate = new Date();
        let date = {
          year: nowDate.getFullYear(),
          month: nowDate.getMonth() + 1,
          date: nowDate.getDate(),
        }
        this.formLabelAlign.date = date.year + '年' + date.month + '月' + date.date + '日' + '/' + this.formLabelAlign.startTime + '-' + this.formLabelAlign.endTime
        let newForm = [this.formLabelAlign.id, this.formLabelAlign.date, this.formLabelAlign.scheduleOf, this.formLabelAlign.completion]
        axios.post("http://192.168.1.37:3000/users/scheduleOfinstart", newForm).then((response) => {
          this.dialogVisible = false
          this.parger()
        })
      },
      handleEdit(val, vali, num) {
        this.show = num
        this.formLabelAlign = vali
        this.formLabelAlign.startTime = vali.date.slice(12, 17)
        this.formLabelAlign.endTime = vali.date.slice(18, 24)
        let nowDate = new Date();
        let date = {
          year: nowDate.getFullYear(),
          month: nowDate.getMonth() + 1,
          date: nowDate.getDate(),
        }
        this.formLabelAlign.date = date.year + '年' + date.month + '月' + date.date + '日' + '/' + this.formLabelAlign.startTime + '-' + this.formLabelAlign.endTime
        this.dialogVisible = true
      },
      logintwo() {
        let newForm = [this.formLabelAlign.date, this.formLabelAlign.scheduleOf, this.formLabelAlign.completion, this.formLabelAlign.id]
        axios.post("http://192.168.1.37:3000/users/scheduleOfupdate", newForm).then((response) => {
          this.dialogVisible = false
          this.parger()
        })
      },
      handleDelete(val, vali) {
        axios.post("http://192.168.1.37:3000/users/scheduleOfdelete", [vali.id]).then((response) => {
          this.parger()
        })
      }
    },
  })





</script>
<style scoped>

</style>