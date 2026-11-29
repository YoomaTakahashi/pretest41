<template>
    <v-app>
        <v-app-bar :color="bg(user.role)" flat elevation="4" class="rounded-b">
            <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
            <v-toolbar-title class="font-weight-bold">NTC EVALUATION SYSTEM</v-toolbar-title>
            <v-spacer></v-spacer>

            <p class="text-center">คุณ : {{ user.fname }} {{ user.lname }} <br> {{ user.role }}</p>
            <v-btn variant="text" @click="logout" icon="mdi-logout"></v-btn>
        </v-app-bar>

        <v-navigation-drawer app color="#404040" width="260" v-model="drawer" :temporary="isMobile" :permanent="!isMobile" >
            <v-list density="comfortable">
                <v-list-item>
                    <v-list-item-title class="font-weight-bold">
                        NTC EVALUATION SYSTEM
                    </v-list-item-title>
                    <div class="mt-3">
                        <v-chip color="white" variant="outlined" ></v-chip>
                    </div>
                </v-list-item>
            </v-list>

            <v-divider color="white" opacity="0.5"></v-divider>

            <v-list density="comfortable">
                <v-list-item v-for="[title,to] in navitem" :key="to" :to="to">
                    <v-list-item-title>
                        {{ title }}
                    </v-list-item-title>
                </v-list-item>
            </v-list>
        </v-navigation-drawer>\

        <v-main>
            <v-container fluid class="py-3">
                <slot></slot>
            </v-container>
            <v-footer class="text-caption justify-center">© 2026 NTC EVALUATION SYSTEM </v-footer>
        </v-main>
    </v-app>
</template>

<script setup lang="ts">
import axios from 'axios'
import { useDisplay } from 'vuetify';
import { api } from '~/API/base';

const user = ref<any>({})
const drawer = ref(false)
const {mdAndDown} = useDisplay()
const isMobile = computed(()=> mdAndDown.value)

const logout = ()=>{
    if(!confirm('ท่านต้องการออกจากระบบใช่หรือไม่')){
        return
    }
    localStorage.removeItem('token')
    navigateTo('/',{replace:true})
}

const roles: Record<string,[string,string][]>={
    'ฝ่ายบุคลากร':[
        ['หน้าหลัก','/Staff/'],
        ['จัดการผู้รับการประเมินผล','/Staff/Manage_eva'],
        ['จัดการกรรมการประเมิน','/Staff/Manage_commit'],
        ['จัดการหัวข้อการประเมิน','/Staff/Topic'],
        ['จัดการตัวชี้วัดการประเมิน','/Staff/Indicate'],
        ['จัดการรอบการประเมิน','/Staff/Round'],
        ['จัดการแบบประเมิน','/Staff/Eva'],
        ['ผลการประเมินของผู้รับการประเมินผล','/Staff/Score_evaList'],
        ['ผลการประเมินของกรรมการประเมิน','/Staff/Score_commitList'],
        ['สถานะการประเมินของผู้รับการประเมิน','/Staff/Status_eva'],
        ['สถานะการประเมินของกรรมการประเมิน','/Staff/Status_commit'],
        ['เอกสารหรือคู่มือการประเมิน','/Staff/Document'],
        ['รายงานผู้รับการประเมินผล','/Staff/Report'],
    ],

    'ผู้รับการประเมินผล':[
        ['หน้าหลัก','/Evaluatee/'],
        ['แก้ไขข้อมูลส่วนตัว','/Evaluatee/Edit_eva'],
        ['แบบประเมินตัวเอง','/Evaluatee/Selfeva'],
        ['ตรวจสอบผลการประเมิน','/Evaluatee/Check_score'],
        ['รายงานคะแนนกาประเมิน','/Evaluatee/Report'],
        ['คู่มือการประเมินผล','/Evaluatee/Doc'],
    ],

    'กรรมการประเมิน':[
        ['รายชื่อผู้รับการประเมิน','/Committee/'],
        ['ดำเนินการประเมิน','/Committee/Show_eva'],
        ['ตรวจสอบและยืนยันผล','/Committee/Check_confirm'],
        ['คู่มือการประเมินผล','/Committee/Doc'],
    ]
}

const navitem = computed(()=> roles[user.value.role] || [])

const fetch = async()=>{
    const token = localStorage.getItem('token')
    try {
        const res = await axios.get(`${api}/profile`,{headers:{Authorization:`Bearer ${token}`}})
        user.value =res.data
    } catch (error) {
        console.error('ERror get',error)
        localStorage.removeItem('token')
        navigateTo('/',{replace:true})
    }
}

onMounted(fetch)

const bg = (role:string)=>{
    if(role === 'ฝ่ายบุคลากร')return '#647687'
    if(role === 'กรรมการประเมิน')return '#007fff'
    if(role === 'ผู้รับการประเมินผล')return '#7d0c14'
}

</script>

<style scoped>

</style>