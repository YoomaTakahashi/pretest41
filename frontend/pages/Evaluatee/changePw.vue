<template>
    <v-container style="max-width: 560px !important;">
        <PageHeader title="เปลี่ยนรหัสผ่านครั้งแรก" subtitle="เปลี่ยนรหัสผ่านครั้งแรกเพื่อความปลอดภัยของท่าน" icon="mdi-lock-reset" color="#7d0c14"></PageHeader>

        <v-form @submit="saveMember">
            <v-card elevation="5" rounded="xl" class="pa-6">
                <v-text-field label="รหัสผ่านเดิม" v-model="form.oldPw" :error-messages="error.oldPw" rounded="lg" variant="outlined"prepend-inner-icon="mdi-lock-outline" :append-inner-icon="show ? 'mdi-eye':'mdi-eye-off'" :type="show ? 'text':'password'" @click:append-inner="show = !show"></v-text-field>
                <v-text-field label="รหัสผ่านใหม่ (6ตัวอักษร)" v-model="form.newPw" :error-messages="error.newPw" rounded="lg" variant="outlined"prepend-inner-icon="mdi-lock" :append-inner-icon="show2 ? 'mdi-eye':'mdi-eye-off'" :type="show2 ? 'text':'password'" @click:append-inner="show2 = !show2"></v-text-field>
                <v-text-field label="ยืนยันรหัสผ่าน" v-model="comfirm" :error-messages="error.comfirm" rounded="lg" variant="outlined"prepend-inner-icon="mdi-lock-check" :append-inner-icon="show3 ? 'mdi-eye':'mdi-eye-off'" :type="show3 ? 'text':'password'" @click:append-inner="show3 = !show3"></v-text-field>
                <v-btn color="#7d0c14" block type="submit" prepend-icon="mdi-content-save">บันทึกคะแนน</v-btn>
            </v-card>
        </v-form>
    </v-container>
</template>

<script setup lang="ts">
import axios from 'axios';
import { api } from '~/API/base';

definePageMeta({layout:false})

const form = ref({
    oldPw:'',
    newPw:''
})

const comfirm = ref('')
const error = ref<Record<string,string>>({})
const show = ref(false)
const show2 = ref(false)
const show3 = ref(false)

function validate(){
    error.value = {}

    if(!form.value.oldPw)error.value.oldPw = 'กรุณากรอกรหัสผ่าน'
    if(form.value.newPw.trim().length < 6)error.value.newPw = 'รหัสผ่านตัวมีอักขระอย่างน้อย 6 ตัว'
    else if(form.value.newPw === form.value.oldPw)error.value.newPw = 'รหัสผ่านต้องไม่ซ้ำกัน'
    if(comfirm.value !== form.value.newPw)error.value.confirm = 'รหัสผ่านไม่ตรงกัน'

    return Object.keys(error.value).length === 0
    
}

const saveMember = async()=>{
    const token = localStorage.getItem('token')
    if(!validate())return
    try {
        await axios.put(`${api}/auth/changePw`,form.value,{headers:{Authorization:`Bearer ${token}`}})
        alert('เปลี่ยนรหัสผ่านสำเร็จ')
        navigateTo('/Evaluatee')
    } catch (error) {
        console.error('Error changePw',error)
    }
}

</script>

<style scoped>

</style>