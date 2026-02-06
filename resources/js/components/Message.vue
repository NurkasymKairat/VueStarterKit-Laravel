<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';
import { computed } from 'vue';
import UserInfo from '@/components/UserInfo.vue';

type User = { id: number; name: string; email?: string };

const page = usePage<any>();

const user = computed<User | null>(() => page.props?.auth?.user ?? null);
</script>

<template>
    <div class="message">
        <div class="message-wrapper">
            <div class="message-item">
                <UserInfo v-if="user" :user="user" />
                <div v-else>Guest</div>
            </div>
        </div>
    </div>
</template>
