<script setup>
import { Link } from '@inertiajs/vue3';

// Same shortcut set for every role in Phase 1 — none of these routes
// are currently role-gated on the backend beyond normal auth (only
// /users is Administrator-only), so there's no visibility distinction
// to make here yet.
const actions = [
    { label: 'Generate Schedule', icon: 'pi-bolt', route: 'scheduling.section-subjects', color: 'blue' },
    { label: 'Manage Sections', icon: 'pi-th-large', route: 'scheduling.sections', color: 'violet' },
    { label: 'Manage Faculty', icon: 'pi-users', route: 'scheduling.faculty', color: 'emerald' },
    { label: 'Manage Rooms', icon: 'pi-building', route: 'scheduling.rooms', color: 'amber' },
    { label: 'Open Reports', icon: 'pi-chart-bar', route: 'reports', color: 'red' },
];

const colorClasses = {
    blue: { text: 'text-blue-600', textDark: 'text-blue-400', glow: 'rgba(37, 99, 235, 0.3)', glowDark: 'rgba(56, 189, 248, 0.3)' },
    violet: { text: 'text-violet-600', textDark: 'text-violet-400', glow: 'rgba(124, 58, 237, 0.3)', glowDark: 'rgba(167, 139, 250, 0.3)' },
    emerald: { text: 'text-emerald-600', textDark: 'text-emerald-400', glow: 'rgba(16, 185, 129, 0.3)', glowDark: 'rgba(52, 211, 153, 0.3)' },
    amber: { text: 'text-amber-600', textDark: 'text-amber-400', glow: 'rgba(217, 119, 6, 0.3)', glowDark: 'rgba(251, 191, 36, 0.3)' },
    red: { text: 'text-red-600', textDark: 'text-red-400', glow: 'rgba(220, 38, 38, 0.3)', glowDark: 'rgba(248, 113, 113, 0.3)' },
};

defineProps({
    isDark: { type: Boolean, default: false },
});
</script>

<template>
    <div class="qa-card rounded-2xl p-5">
        <p class="mb-4 text-lg font-bold text-white">Quick Actions</p>
        <div class="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-5">
            <Link
                v-for="action in actions"
                :key="action.route"
                :href="route(action.route)"
                class="neu-card neu-card--clickable flex flex-col items-center gap-2 rounded-xl px-3 py-4 text-center"
            >
                <span
                    class="neu-icon-well neu-glow flex h-10 w-10 items-center justify-center rounded-full"
                    :class="isDark ? colorClasses[action.color].textDark : colorClasses[action.color].text"
                    :style="{ '--neu-glow-color': isDark ? colorClasses[action.color].glowDark : colorClasses[action.color].glow }"
                >
                    <i :class="['pi', action.icon]"></i>
                </span>
                <span class="text-xs font-semibold" :class="isDark ? 'text-slate-300' : 'text-slate-600'">{{ action.label }}</span>
            </Link>
        </div>
    </div>
</template>

<style scoped>
/* The container card uses the ID card header design from the login page:
   blue gradient, faint dot pattern, and the red accent line along the
   bottom edge. The action tiles inside keep their normal look. */
.qa-card {
    position: relative;
    overflow: hidden;
    border-bottom: 4px solid #ef3340;
    background:
        radial-gradient(rgba(255, 255, 255, 0.18) 1px, transparent 1.3px) 0 0 / 12px 12px,
        linear-gradient(135deg, #1b2cc1 0%, #2563eb 55%, #0ea5e9 100%);
    box-shadow: 0 10px 24px -10px rgba(2, 30, 84, 0.5);
}
</style>