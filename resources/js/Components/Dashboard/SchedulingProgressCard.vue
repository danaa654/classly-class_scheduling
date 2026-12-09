<script setup>
import { Link, usePage } from '@inertiajs/vue3';
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';

const props = defineProps({
    progress: {
        type: Object,
        required: true,
        // { overall_percent, sections_scheduled, sections_total,
        //   faculty_assigned, rooms_assigned, total_subjects }
    },
    // Number of fully scheduled subjects (Dashboard passes kpis.scheduled_subjects).
    scheduled: { type: Number, default: null },
    isDark: { type: Boolean, default: false },
});

const page = usePage();
// The term THIS user is viewing (their Viewing Academic Term switch), not the
// system-wide Active term — the numbers on this card are computed for it.
const termLabel = computed(() => {
    const term = page.props.viewingAcademicTerm ?? page.props.activeAcademicTerm;
    return term?.semester?.name ?? 'This Semester';
});

// Ring is blue while work remains and turns green once everything is scheduled.
const done = computed(() => (props.progress.overall_percent ?? 0) >= 100);
const remaining = computed(() => (props.scheduled === null ? null : Math.max(0, props.progress.total_subjects - props.scheduled)));

/* ---------- ring (the page's one load-in moment) ---------- */
const R = 52;
const C = 2 * Math.PI * R;
const target = computed(() => Math.min(Math.max(props.progress.overall_percent ?? 0, 0), 100));
const shown = ref(0);
let frame = null;

// Animates the ring/number from wherever it currently is to `to`. Runs on mount
// and again whenever the percent changes (e.g. the user switches Viewing Term),
// so the ring never keeps showing the previous term's value.
const animateTo = (to) => {
    if (frame) cancelAnimationFrame(frame);

    if (window.matchMedia?.('(prefers-reduced-motion: reduce)').matches) {
        shown.value = to;
        return;
    }
    const from = shown.value;
    const start = performance.now();
    const duration = 900;
    const tick = (now) => {
        const t = Math.min((now - start) / duration, 1);
        const eased = 1 - Math.pow(1 - t, 3);
        shown.value = from + (to - from) * eased;
        if (t < 1) frame = requestAnimationFrame(tick);
    };
    frame = requestAnimationFrame(tick);
};

onMounted(() => animateTo(target.value));
watch(target, (value) => animateTo(value));
onBeforeUnmount(() => frame && cancelAnimationFrame(frame));

const dashOffset = computed(() => C * (1 - shown.value / 100));

const pctOf = (value, total) => (total > 0 ? Math.min(100, Math.round((value / total) * 100)) : 0);

const stats = computed(() =>
    [
        { label: 'Sections Scheduled', icon: 'pi-book', tone: 'blue', value: props.progress.sections_scheduled, total: props.progress.sections_total },
        { label: 'Faculty Assigned', icon: 'pi-users', tone: 'violet', value: props.progress.faculty_assigned, total: props.progress.total_subjects },
        { label: 'Rooms Assigned', icon: 'pi-building', tone: 'emerald', value: props.progress.rooms_assigned, total: props.progress.total_subjects },
    ].map((stat) => ({ ...stat, pct: pctOf(stat.value, stat.total) })),
);
</script>

<template>
    <div class="neu-card sp" :class="{ 'sp--dark': isDark }">
        <!-- Header -->
        <div class="sp-head">
            <div class="sp-title">
                <svg viewBox="0 0 24 24" class="sp-title-icon" aria-hidden="true">
                    <rect x="3" y="12" width="5" height="9" rx="1.5" fill="currentColor" />
                    <rect x="10" y="6" width="5" height="15" rx="1.5" fill="currentColor" />
                    <rect x="17" y="3" width="4" height="18" rx="1.5" fill="currentColor" />
                </svg>
                <h2>Scheduling Progress</h2>
            </div>
            <span class="sp-term">
                <i class="pi pi-calendar"></i>
                {{ termLabel }}
            </span>
        </div>

        <div class="sp-body">
            <!-- Ring -->
            <div class="sp-ring-col">
                <div class="sp-ring">
                    <svg viewBox="0 0 120 120" class="sp-ring-svg" role="img" :aria-label="`${progress.overall_percent}% of subjects scheduled`">
                        <defs>
                            <linearGradient id="sp-grad-blue" x1="0" y1="0" x2="1" y2="1">
                                <stop offset="0%" stop-color="#3b82f6" />
                                <stop offset="100%" stop-color="#1d4ed8" />
                            </linearGradient>
                            <linearGradient id="sp-grad-green" x1="0" y1="0" x2="1" y2="1">
                                <stop offset="0%" stop-color="#34d399" />
                                <stop offset="100%" stop-color="#059669" />
                            </linearGradient>
                        </defs>
                        <circle cx="60" cy="60" :r="R" fill="none" stroke-width="12" class="sp-track" />
                        <circle
                            cx="60"
                            cy="60"
                            :r="R"
                            fill="none"
                            stroke-width="12"
                            stroke-linecap="round"
                            :stroke="done ? 'url(#sp-grad-green)' : 'url(#sp-grad-blue)'"
                            :stroke-dasharray="C"
                            :stroke-dashoffset="dashOffset"
                        />
                    </svg>
                    <div class="sp-ring-center">
                        <span class="sp-pct">{{ Math.round(shown) }}<small>%</small></span>
                        <span class="sp-pct-label">Completed</span>
                    </div>
                </div>

                <p v-if="progress.total_subjects > 0 && remaining !== null" class="sp-caption">
                    <template v-if="remaining === 0">Every subject has a day and time.</template>
                    <template v-else>
                        {{ remaining }} {{ remaining === 1 ? 'subject is' : 'subjects are' }} still waiting for a day and time.
                    </template>
                </p>
                <p v-else-if="progress.total_subjects === 0" class="sp-caption">No subjects to schedule yet.</p>
            </div>

            <!-- Stat rows + action -->
            <div class="sp-side">
                <div class="sp-rows">
                    <div v-for="stat in stats" :key="stat.label" class="sp-row" :class="`sp-row--${stat.tone}`">
                        <span class="sp-row-icon"><i :class="['pi', stat.icon]"></i></span>
                        <div class="sp-row-main">
                            <div class="sp-row-top">
                                <p class="sp-row-label">{{ stat.label }}</p>
                                <p class="sp-row-value">{{ stat.value }} <span>/ {{ stat.total }}</span></p>
                            </div>
                            <div class="sp-bar"><div class="sp-bar-fill" :style="{ width: stat.pct + '%' }"></div></div>
                        </div>
                    </div>
                </div>

                <div class="sp-action">
                    <Link :href="route('scheduling.section-subjects')" class="sp-btn">
                        Open Section Subjects
                        <i class="pi pi-arrow-right text-xs"></i>
                    </Link>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.sp {
    display: flex;
    height: 100%;
    flex-direction: column;
    padding: 0.9rem 1rem;
    border-radius: 1.1rem;
}
.sp-head {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
}
.sp-title {
    display: flex;
    align-items: center;
    gap: 0.75rem;
}
.sp-title h2 {
    font-size: 1.05rem;
    font-weight: 800;
    letter-spacing: -0.01em;
    color: #1e3a8a;
}
.sp-title-icon {
    width: 1.3rem;
    height: 1.3rem;
    color: #2563eb;
}
.sp-term {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.3rem 0.75rem;
    border-radius: 9999px;
    font-size: 0.75rem;
    font-weight: 600;
    color: #334155;
    background: rgba(241, 245, 249, 0.9);
    border: 1px solid rgba(15, 23, 42, 0.06);
}
.sp-term i {
    color: #475569;
}

.sp-body {
    display: grid;
    flex: 1;
    gap: 0.8rem;
    margin-top: 0.6rem;
    grid-template-columns: 1fr;
}
@media (min-width: 640px) {
    .sp-body {
        grid-template-columns: 8rem minmax(0, 1fr);
    }
    .sp-side {
        padding-left: 0.8rem;
        border-left: 1px solid rgba(15, 23, 42, 0.1);
    }
}

/* Ring */
.sp-ring-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.6rem;
}
.sp-ring {
    position: relative;
    width: 7rem;
    height: 7rem;
}
.sp-ring-svg {
    width: 100%;
    height: 100%;
    transform: rotate(-90deg);
}
.sp-track {
    stroke: #e2e8f0;
}
.sp-ring-center {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}
.sp-pct {
    font-size: 1.8rem;
    font-weight: 800;
    line-height: 1;
    letter-spacing: -0.03em;
    color: #1e3a8a;
    font-variant-numeric: tabular-nums;
}
.sp-pct small {
    font-size: 0.95rem;
    font-weight: 700;
}
.sp-pct-label {
    margin-top: 0.1rem;
    font-size: 0.68rem;
    font-weight: 600;
    color: #1e3a8a;
}
.sp-caption {
    max-width: 8rem;
    text-align: center;
    font-size: 0.66rem;
    line-height: 1.35;
    color: #64748b;
}

/* Stat rows */
.sp-side {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 0.6rem;
    min-width: 0;
}
.sp-rows {
    display: grid;
    gap: 0.4rem;
}
.sp-row {
    --c1: #3b82f6;
    --c2: #1d4ed8;
    --soft: #e6eefe;
    display: flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.4rem 0.7rem;
    border-radius: 0.75rem;
    background: rgba(255, 255, 255, 0.7);
    border: 1px solid rgba(15, 23, 42, 0.05);
    box-shadow: 0 6px 14px -10px rgba(15, 23, 42, 0.25);
}
.sp-row--violet {
    --c1: #a855f7;
    --c2: #7e22ce;
    --soft: #f1e6fd;
}
.sp-row--emerald {
    --c1: #10b981;
    --c2: #047857;
    --soft: #dff5ea;
}
.sp-row-icon {
    display: flex;
    flex: none;
    align-items: center;
    justify-content: center;
    width: 1.7rem;
    height: 1.7rem;
    border-radius: 0.55rem;
    font-size: 0.8rem;
    color: var(--c2);
    background: var(--soft);
}
.sp-row-main {
    min-width: 0;
    flex: 1;
}
.sp-row-top {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.5rem;
}
.sp-row-label {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    font-size: 0.74rem;
    font-weight: 600;
    color: #1e293b;
}
.sp-row-value {
    flex: none;
    font-size: 0.9rem;
    font-weight: 800;
    color: #0f172a;
    font-variant-numeric: tabular-nums;
}
.sp-row-value span {
    font-size: 0.7rem;
    font-weight: 500;
    color: #94a3b8;
}
.sp-bar {
    height: 0.25rem;
    margin-top: 0.25rem;
    overflow: hidden;
    border-radius: 9999px;
    background: #e2e8f0;
}
.sp-bar-fill {
    height: 100%;
    border-radius: 9999px;
    background: linear-gradient(90deg, var(--c1), var(--c2));
    transition: width 0.7s ease;
}

/* Button */
.sp-action {
    display: flex;
    justify-content: flex-end;
}
.sp-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.4rem 0.9rem;
    border-radius: 9999px;
    font-size: 0.74rem;
    font-weight: 700;
    color: #fff;
    background: linear-gradient(135deg, #2563eb, #1d4ed8);
    box-shadow: 0 12px 22px -10px rgba(37, 99, 235, 0.7);
    transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.sp-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 16px 26px -10px rgba(37, 99, 235, 0.8);
}

/* Dark mode */
.sp--dark .sp-title h2,
.sp--dark .sp-pct,
.sp--dark .sp-pct-label {
    color: #fff;
}
.sp--dark .sp-title-icon {
    color: #60a5fa;
}
.sp--dark .sp-term {
    color: #e2e8f0;
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.12);
}
.sp--dark .sp-term i,
.sp--dark .sp-caption {
    color: #94a3b8;
}
.sp--dark .sp-track,
.sp--dark .sp-bar {
    stroke: rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.12);
}
.sp--dark .sp-track {
    background: none;
}
.sp--dark .sp-side {
    border-color: rgba(255, 255, 255, 0.12);
}
.sp--dark .sp-row {
    background: rgba(255, 255, 255, 0.05);
    border-color: rgba(255, 255, 255, 0.08);
    box-shadow: none;
}
.sp--dark .sp-row-icon {
    background: rgba(255, 255, 255, 0.1);
    color: var(--c1);
}
.sp--dark .sp-row-label {
    color: #e2e8f0;
}
.sp--dark .sp-row-value {
    color: #fff;
}
</style>