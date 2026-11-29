<template>
    <v-card :color="color" elevation="5" rounded="xl" class="mb-6 pa-6">
        <div class="d-flex align-center">
            <v-icon :icon="icon" size="43" class="me-4"></v-icon>
            <div>
                <div class="text-headline-small font-weught-bold">{{ title }}</div>
                <div class="text-body-medium" v-if="subtitle">{{ subtitle }}</div>
            </div>
        </div>
    </v-card>
</template>

<script setup lang="ts">
defineProps({
    title:String,
    subtitle:String,
    icon:String,
    color:{type:String,default:'blue-grey'}
})
</script>

<style scoped>

</style>