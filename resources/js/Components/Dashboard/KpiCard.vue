<script setup>
import { Link } from '@inertiajs/vue3';
import { computed } from 'vue';

// A single KPI summary card (Active Sections, Faculty Members, Rooms,
// Scheduled Subjects, ...). Soft pastel gradient card with a solid
// gradient icon tile on the left and a decorative blob in the corner.
const props = defineProps({
    label: { type: String, required: true },
    value: { type: [String, Number], required: true },
    // Optional "X / Y" style secondary value, e.g. Scheduled Subjects.
    valueSuffix: { type: String, default: '' },
    icon: { type: String, required: true },
    color: {
        type: String,
        default: 'blue',
        validator: (value) => ['blue', 'emerald', 'amber', 'violet'].includes(value),
    },
    // Route name to navigate to when the card is clicked. Omit for a non-clickable card.
    href: { type: String, default: null },
    isDark: { type: Boolean, default: false },
});

const PALETTE = {
    blue: { from: '#3b82f6', to: '#1d4ed8', tint: '#e6eefe', tint2: '#f4f8ff', blob: '#bfd6fb', ring: 'rgba(37, 99, 235, 0.35)' },
    emerald: { from: '#10b981', to: '#047857', tint: '#e3f6ee', tint2: '#f3fbf7', blob: '#c4ead8', ring: 'rgba(16, 185, 129, 0.35)' },
    violet: { from: '#8b5cf6', to: '#6d28d9', tint: '#ece7fd', tint2: '#f7f4ff', blob: '#d9cffa', ring: 'rgba(124, 58, 237, 0.35)' },
    amber: { from: '#fb923c', to: '#ea580c', tint: '#fdeadb', tint2: '#fff6ee', blob: '#fbd5b3', ring: 'rgba(234, 88, 12, 0.35)' },
};

const isClickable = computed(() => !!props.href);
const palette = computed(() => PALETTE[props.color] ?? PALETTE.blue);
const cardVars = computed(() => ({
    '--kpi-from': palette.value.from,
    '--kpi-to': palette.value.to,
    '--kpi-tint': palette.value.tint,
    '--kpi-tint2': palette.value.tint2,
    '--kpi-blob': palette.value.blob,
    '--kpi-ring': palette.value.ring,
}));
</script>

<template>
    <component
        :is="isClickable ? Link : 'div'"
        :href="isClickable ? route(href) : undefined"
        class="kpi"
        :class="{ 'kpi--dark': isDark, 'kpi--clickable': isClickable }"
        :style="cardVars"
    >
        <span class="kpi-blob" aria-hidden="true"></span>

        <span class="kpi-icon">
            <i :class="['pi', icon]"></i>
        </span>

        <div class="kpi-text">
            <p class="kpi-label">{{ label }}</p>
            <p class="kpi-value">
                {{ value }}<span v-if="valueSuffix" class="kpi-suffix"> {{ valueSuffix }}</span>
            </p>
        </div>
    </component>
</template>

<style scoped>
.kpi {
    position: relative;
    display: flex;
    align-items: center;
    gap: 0.8rem;
    overflow: hidden;
    padding: 0.85rem 1rem;
    border-radius: 1rem;
    border: 1.5px solid rgba(255, 255, 255, 0.9);
    background: linear-gradient(135deg, var(--kpi-tint) 0%, var(--kpi-tint2) 100%);
    box-shadow: 0 10px 24px -14px var(--kpi-ring), 0 2px 6px -2px rgba(15, 23, 42, 0.08);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.kpi--clickable {
    cursor: pointer;
}
.kpi--clickable:hover {
    transform: translateY(-2px);
    box-shadow: 0 16px 30px -14px var(--kpi-ring), 0 2px 6px -2px rgba(15, 23, 42, 0.1);
}
.kpi-blob {
    position: absolute;
    right: -1.2rem;
    bottom: -1.8rem;
    width: 5rem;
    height: 4rem;
    border-radius: 100% 0 0 0;
    background: var(--kpi-blob);
    opacity: 0.85;
    pointer-events: none;
}
.kpi-icon {
    position: relative;
    z-index: 1;
    display: flex;
    flex: none;
    align-items: center;
    justify-content: center;
    width: 2.7rem;
    height: 2.7rem;
    border-radius: 0.8rem;
    color: #fff;
    font-size: 1.15rem;
    background: linear-gradient(145deg, var(--kpi-from), var(--kpi-to));
    box-shadow: 0 10px 18px -8px var(--kpi-to), inset 0 1px 0 rgba(255, 255, 255, 0.35);
}
.kpi-text {
    position: relative;
    z-index: 1;
    min-width: 0;
}
.kpi-label {
    font-size: 0.78rem;
    font-weight: 600;
    color: #475569;
}
.kpi-value {
    margin-top: 0.1rem;
    font-size: 1.5rem;
    font-weight: 800;
    line-height: 1.1;
    letter-spacing: -0.02em;
    color: #0f172a;
}
.kpi-suffix {
    font-size: 1rem;
    font-weight: 600;
    color: #64748b;
}

/* Dark mode */
.kpi--dark {
    border-color: rgba(255, 255, 255, 0.08);
    background: linear-gradient(135deg, rgba(255, 255, 255, 0.07) 0%, rgba(255, 255, 255, 0.03) 100%);
    box-shadow: 0 10px 24px -14px rgba(0, 0, 0, 0.7);
}
.kpi--dark .kpi-blob {
    opacity: 0.14;
}
.kpi--dark .kpi-label {
    color: #cbd5e1;
}
.kpi--dark .kpi-value {
    color: #fff;
}
.kpi--dark .kpi-suffix {
    color: #94a3b8;
}
</style>