<script setup>
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { computed, onMounted, ref } from 'vue';
import Swal from 'sweetalert2';
import AppLayout from '@/Layouts/AppLayout.vue';
import KpiCard from '@/Components/Dashboard/KpiCard.vue';
import SchedulingProgressCard from '@/Components/Dashboard/SchedulingProgressCard.vue';
import ConflictPanel from '@/Components/Dashboard/ConflictPanel.vue';
import QuickActions from '@/Components/Dashboard/QuickActions.vue';
import InfoPopover from '@/Components/InfoPopover.vue';
import LiveClock from '@/Components/Dashboard/LiveClock.vue';
import RoomOccupancyCard from '@/Components/Dashboard/RoomOccupancyCard.vue';
import FacultyTodayCard from '@/Components/Dashboard/FacultyTodayCard.vue';
import { collegeAccentVars } from '@/composables/useCollegeColors';

const props = defineProps({
    roles: {
        type: Array,
        default: () => [],
    },
    overview: {
        type: Object,
        required: true,
        // { scope, kpis, progress, conflicts } — see DashboardService::overview()
    },
});

// Day/moment currently shown by the Room Occupancy card; feeds the Faculty Today sidebar.
const occupancy = ref({ day: null, minute: 0, live: true, rooms: [], loading: true });

const page = usePage();
const user = page.props.auth.user;

// SCHOOL BRANDING — shared globally by HandleInertiaRequests from
// Settings → General (single source of truth).
const schoolBranding = computed(() => page.props.schoolBranding ?? { name: null, logoUrl: null });

/**
 * An Administrator required this user to change their password (User
 * Management > "Require password change on next login"). Rather than
 * relying only on the middleware's forced redirect, the Dashboard
 * also greets them with a blocking prompt on load pointing straight
 * at the right Manage Account tab — Administrators manage their own
 * account from User Management, everyone else from Settings (see
 * UsersController::updateAccount()).
 */
function promptPasswordChangeIfRequired() {
    if (!user?.must_change_password) return;

    const isAdministrator = props.roles.includes('Administrator');
    const target = isAdministrator ? route('users', { tab: 'account' }) : route('settings', { tab: 'account' });

    Swal.fire({
        icon: 'warning',
        title: 'Password Change Required',
        text: 'An Administrator requires you to change your password before continuing.',
        confirmButtonText: 'Change Password',
        confirmButtonColor: '#2563EB',
        allowOutsideClick: false,
        allowEscapeKey: false,
    }).then((result) => {
        if (result.isConfirmed) {
            router.visit(target);
        }
    });
}

// The live clock is its own component (LiveClock) so its per-second
// tick never re-renders the whole Dashboard.
onMounted(() => {
    promptPasswordChangeIfRequired();
});

// Shared on every page by HandleInertiaRequests — the Academic Term
// currently marked Active, if any. Scheduling can't run without one,
// so the Dashboard nudges Admins/Registrars to set it up.
const activeAcademicTerm = computed(() => page.props.activeAcademicTerm);
const activeAcademicTermLabel = computed(() => {
    const term = activeAcademicTerm.value;
    if (!term) return null;

    return [term.school_year?.name, term.semester?.name].filter(Boolean).join(' • ');
});

const kpis = computed(() => props.overview.kpis);
const progress = computed(() => props.overview.progress);
const conflicts = computed(() => props.overview.conflicts);
const scope = computed(() => props.overview.scope);

const roleLabel = computed(() => props.roles.join(', ') || 'No role assigned');

// HERO COLOUR — follows the user's scope. A Dean/OIC (college scope) gets a
// gradient built from their College's colour (Settings -> College Colors);
// Administrator, Registrar, Assistant Dean and any college without a colour
// use the red default. Text sits on the dark left side of the gradient, so the
// stops are shaded toward black to keep white text readable even on yellow.
const DEFAULT_HERO_COLOR = '#E11D2E';
const HEX = /^#[0-9a-f]{6}$/i;
const heroBase = computed(() => {
    const collegeId = scope.value?.college_id;
    const hex = collegeId != null ? page.props.collegeColors?.[collegeId] : null;
    return HEX.test(hex ?? '') ? hex : DEFAULT_HERO_COLOR;
});
const shade = (hex, amount) => {
    const [r, g, b] = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16));
    const mixed = [r, g, b].map((c) => Math.round(c * (1 - amount)));
    return `rgb(${mixed[0]}, ${mixed[1]}, ${mixed[2]})`;
};
const heroGradient = computed(
    () => `linear-gradient(120deg, ${shade(heroBase.value, 0.64)} 0%, ${shade(heroBase.value, 0.34)} 50%, ${shade(heroBase.value, 0.04)} 100%)`,
);

// Nametag palette (CSS vars) derived from the same base colour the old gradient used.
const heroAccent = computed(() => collegeAccentVars(heroBase.value));

const heroPhoto = computed(() => user?.profile_photo_url || schoolBranding.value.logoUrl || null);
const userInitial = computed(() => (user?.name || '?').trim().charAt(0).toUpperCase());

const hour = new Date().getHours();
const greeting = hour < 12 ? 'Good morning' : hour < 18 ? 'Good afternoon' : 'Good evening';
</script>

<template>
    <Head title="Dashboard" />

    <AppLayout v-slot="{ isDark }">
        <!-- No Active Academic Term — scheduling can't run yet -->
        <Link
            v-if="!activeAcademicTerm"
            :href="route('academic-calendar')"
            class="mb-6 flex items-start gap-4 rounded-2xl border px-5 py-4 transition-colors group"
            :class="isDark
                ? 'border-amber-400/25 bg-amber-500/10 hover:bg-amber-500/15'
                : 'border-amber-200 bg-amber-50 hover:bg-amber-100'"
        >
            <span
                class="flex h-10 w-10 flex-none items-center justify-center rounded-full"
                :class="isDark ? 'bg-amber-400/15 text-amber-400 group-hover:bg-amber-400/25' : 'bg-amber-100 text-amber-600 group-hover:bg-amber-200'"
            >
                <i class="pi pi-exclamation-triangle text-lg"></i>
            </span>
            <div class="flex-1">
                <p class="font-semibold" :class="isDark ? 'text-amber-300' : 'text-amber-900'">No Active Academic Term</p>
                <p class="mt-0.5 text-sm" :class="isDark ? 'text-amber-200/80' : 'text-amber-800'">
                    Admin and Registrar need to set the Active Academic Term (School Year, Semester, and Scheduling Preferences)
                    before scheduling can start.
                </p>
            </div>
            <span
                class="flex-none self-center text-sm font-semibold whitespace-nowrap"
                :class="isDark ? 'text-amber-300 group-hover:text-amber-200' : 'text-amber-700 group-hover:text-amber-900'"
            >
                Set Academic Term
                <i class="pi pi-arrow-right ml-1 text-xs"></i>
            </span>
        </Link>

        <!-- BACKDROP — same idea as My Schedule: campus photo (night photo in dark mode)
             under a colour wash, fixed behind the page so the cards scroll over it. -->
        <div
            class="pointer-events-none fixed inset-0 -z-10 overflow-hidden bg-gradient-to-br"
            :class="isDark ? 'from-[#0C2340] via-[#0B1B33] to-[#0B1220]' : 'from-[#7DD3FC] via-[#38BDF8] to-[#0284C7]'"
            aria-hidden="true"
        >
            <img :src="isDark ? '/bg-dark.png' : '/bg.png'" alt="" class="h-full w-full scale-105 object-cover object-[right_bottom] blur-[3px]" />
            <div
                class="absolute inset-0 bg-gradient-to-r"
                :class="isDark ? 'from-[#0B1220]/85 via-[#0B1220]/55 to-[#0B1220]/25' : 'from-[#1D9BF0]/60 via-[#38BDF8]/25 to-transparent'"
            ></div>
        </div>

        <div class="dash-scope">
        <!-- 1. Header (hero) — nametag: photo badge + greeting, in the role's/college's colour -->
        <section class="dh mb-6" :class="{ 'dh--dark': isDark }" :style="heroAccent">
            <div class="dh-campus" aria-hidden="true"></div>
            <div class="dh-corner" aria-hidden="true"></div>
            <div class="dh-swoosh" aria-hidden="true"></div>

            <!-- Badge: the signed-in user's own profile photo; the school logo is only the
                 fallback for accounts that haven't uploaded one, then their initial. -->
            <div class="dh-badge">
                <img
                    v-if="heroPhoto"
                    :src="heroPhoto"
                    alt=""
                    class="dh-photo"
                    @error="$event.target.style.display = 'none'"
                />
                <span v-else class="dh-photo dh-photo--initial">{{ userInitial }}</span>
            </div>

            <div class="dh-body">
                <div class="dh-main">
                    <p v-if="schoolBranding.name" class="dh-school">{{ schoolBranding.name }}</p>
                    <h1 class="dh-greeting">
                        {{ greeting }}, {{ user.name }}!
                        <InfoPopover
                            title="Dashboard"
                            :paragraphs="[
                                'A quick overview of scheduling status scoped to your role — summary counts, scheduling progress, and any conflicts that need attention.',
                            ]"
                            :bullets="[
                                'The KPI cards reflect the active academic term shown at the top right.',
                                'Conflicts listed here are visual indicators only — the server always re-validates before anything is saved.',
                                'What you see is scoped to your role: a Dean/OIC sees only their college\'s data.',
                            ]"
                        />
                    </h1>

                    <div class="dh-pills">
                        <span class="dh-pill dh-pill--solid">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3 4 6v5c0 5 3.4 8.4 8 10 4.6-1.6 8-5 8-10V6l-8-3Z" /><path d="m9 12 2 2 4-4" /></svg>
                            {{ roleLabel }}
                        </span>
                        <span v-if="scope.label" class="dh-pill dh-pill--soft">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9" /><path d="M3 12h18M12 3c3 3 3 15 0 18M12 3c-3 3-3 15 0 18" /></svg>
                            {{ scope.label }}
                        </span>
                    </div>

                    <p class="dh-clock">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="9" /><path d="M12 7v5l3 2" /></svg>
                        <LiveClock :is-dark="isDark" />
                    </p>
                </div>

                <div v-if="activeAcademicTermLabel" class="dh-term">
                    <span class="relative flex h-2.5 w-2.5">
                        <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-emerald-400 opacity-75"></span>
                        <span class="relative inline-flex h-2.5 w-2.5 rounded-full bg-emerald-500"></span>
                    </span>
                    <span class="dh-term-active">Active</span>
                    <span class="dh-term-sep"></span>
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4.5" width="18" height="16.5" rx="3" /><path d="M3 10h18M8 2.5v4M16 2.5v4" /></svg>
                    <span class="dh-term-label">{{ activeAcademicTermLabel }}</span>
                </div>
            </div>
        </section>

        <!-- 2. Summary Cards -->
        <div class="mb-6 grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
            <KpiCard
                label="Active Sections"
                :value="kpis.active_sections"
                icon="pi-th-large"
                color="blue"
                href="scheduling.sections"
                :is-dark="isDark"
            />
            <KpiCard
                label="Faculty Members"
                :value="kpis.faculty_members"
                icon="pi-users"
                color="emerald"
                href="scheduling.faculty"
                :is-dark="isDark"
            />
            <KpiCard
                label="Available Rooms"
                :value="kpis.rooms"
                icon="pi-building"
                color="violet"
                href="scheduling.rooms"
                :is-dark="isDark"
            />
            <KpiCard
                label="Scheduled Subjects"
                :value="kpis.scheduled_subjects"
                :value-suffix="`/ ${kpis.total_subjects}`"
                icon="pi-calendar-plus"
                color="amber"
                href="scheduling.section-subjects"
                :is-dark="isDark"
            />
        </div>

        <!-- 3. Scheduling Progress + 4. Conflict Detection -->
        <div class="mb-6 grid grid-cols-1 gap-4 xl:grid-cols-2">
            <SchedulingProgressCard :progress="progress" :scheduled="kpis.scheduled_subjects" :is-dark="isDark" />
            <ConflictPanel :conflicts="conflicts" :roles="roles" :progress="progress" :scheduled="kpis.scheduled_subjects" :is-dark="isDark" />
        </div>

        <!-- 5. Room Occupancy — which rooms have a class at the chosen day/time (defaults to right now) -->
        <!-- + Faculty Today sidebar: who has a class on the selected day -->
        <div class="mb-6 grid grid-cols-1 gap-4 xl:grid-cols-[minmax(0,1fr)_21rem]">
            <RoomOccupancyCard :is-dark="isDark" :accent="heroBase" @snapshot="occupancy = $event" />
            <FacultyTodayCard
                :is-dark="isDark"
                :accent="heroBase"
                :day="occupancy.day"
                :minute="occupancy.minute"
                :live="occupancy.live"
                :rooms="occupancy.rooms"
                :loading="occupancy.loading"
            />
        </div>

        <!-- 9. Quick Actions -->
        <div class="mb-6">
            <QuickActions :is-dark="isDark" />
        </div>
        </div>
    </AppLayout>
</template>

<style>
/* Frosted-glass cards on the Dashboard only (scoped by .dash-scope) so the
   campus-photo backdrop shows through, like My Schedule. Dialogs/popovers are
   teleported to <body>, so they keep their normal solid look. */
.dash-scope .neu-card {
    background: rgba(255, 255, 255, 0.74);
    border-color: rgba(255, 255, 255, 0.75);
    box-shadow: 0 10px 30px -12px rgba(2, 132, 199, 0.28);
    -webkit-backdrop-filter: blur(14px);
    backdrop-filter: blur(14px);
}
.dark .dash-scope .neu-card {
    background: rgba(11, 18, 32, 0.6);
    border-color: rgba(255, 255, 255, 0.1);
    box-shadow: 0 10px 30px -12px rgba(0, 0, 0, 0.55);
}
.dash-scope .neu-card .neu-card {
    /* Quick-action tiles sit inside a glass card; keep them a touch lighter so they read as buttons. */
    background: rgba(255, 255, 255, 0.55);
    box-shadow: none;
}
.dark .dash-scope .neu-card .neu-card {
    background: rgba(255, 255, 255, 0.06);
}

/* ===== Dashboard hero — nametag (same family as My Schedule's header) =====
   Coloured by the scope's College Color (red by default) via --nt-* vars. */
.dh {
    --nt-base: #e11d2e;
    --nt-light: #f0626e;
    --nt-deep: #7a0f19;
    --nt-deeper: #4d0a10;
    --nt-ink: #4d0a10;
    --nt-tint: rgba(225, 29, 46, 0.2);
    --nt-wash: rgba(225, 29, 46, 0.14);
    --nt-on: #fff;
    position: relative;
    display: flex;
    align-items: stretch;
    overflow: hidden;
    border-radius: 1.6rem;
    border: 1.5px solid var(--nt-base);
    background: linear-gradient(100deg, rgba(255, 255, 255, 0.88) 0%, rgba(255, 255, 255, 0.66) 55%, rgba(255, 255, 255, 0.34) 100%);
    -webkit-backdrop-filter: blur(16px) saturate(1.2);
    backdrop-filter: blur(16px) saturate(1.2);
    box-shadow: 0 16px 34px -16px var(--nt-base);
    color: var(--nt-ink);
}
.dh--dark {
    background: linear-gradient(100deg, rgba(11, 18, 32, 0.82) 0%, rgba(11, 18, 32, 0.58) 60%, rgba(11, 18, 32, 0.38) 100%);
    box-shadow: 0 16px 34px -16px rgba(0, 0, 0, 0.6);
    color: #fff;
}
.dh-campus {
    position: absolute;
    inset: 0 0 0 52%;
    background: url('/bg.png') right center / cover no-repeat;
    filter: saturate(1.12) contrast(1.06);
    -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 28%);
    mask-image: linear-gradient(to right, transparent 0%, #000 28%);
    pointer-events: none;
}
.dh--dark .dh-campus {
    background-image: url('/bg-dark.png');
}
.dh-corner {
    position: absolute;
    top: 0;
    right: 0;
    width: 5rem;
    height: 2.6rem;
    border-bottom-left-radius: 100%;
    background: linear-gradient(135deg, var(--nt-light), var(--nt-base));
    opacity: 0.9;
    pointer-events: none;
}
.dh-swoosh,
.dh-badge {
    border-radius: 0 42% 42% 0 / 0 50% 50% 0;
}
.dh-swoosh {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    width: 10.2rem;
    background: linear-gradient(160deg, var(--nt-light), var(--nt-base));
}
.dh-badge {
    position: relative;
    z-index: 1;
    flex: none;
    width: 9.4rem;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.1rem 0.8rem 1.1rem 0.4rem;
    background: linear-gradient(160deg, var(--nt-deeper) 0%, var(--nt-deep) 100%);
    box-shadow: 6px 0 16px -8px rgba(0, 0, 0, 0.5);
}
.dh-photo {
    width: 6.4rem;
    height: 6.4rem;
    border-radius: 9999px;
    border: 4px solid #fff;
    object-fit: cover;
    background: rgba(255, 255, 255, 0.15);
    box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.28), 0 8px 20px -8px rgba(0, 0, 0, 0.5);
}
.dh-photo--initial {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2.4rem;
    font-weight: 700;
    color: #fff;
}
.dh-body {
    position: relative;
    z-index: 1;
    min-width: 0;
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 1.1rem 1.5rem 1.1rem 1.6rem;
}
.dh-main {
    min-width: 0;
}
.dh-school {
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #52607a;
}
.dh--dark .dh-school {
    color: #cbd5e1;
}
.dh-greeting {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.4rem;
    margin-top: 0.2rem;
    font-size: clamp(1.3rem, 2.8vw, 1.9rem);
    font-weight: 800;
    line-height: 1.15;
    letter-spacing: -0.02em;
    color: var(--nt-ink);
}
.dh--dark .dh-greeting {
    color: #fff;
}
.dh-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-top: 0.6rem;
}
.dh-pill {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.32rem 0.8rem;
    border-radius: 9999px;
    font-size: 0.76rem;
    font-weight: 700;
    line-height: 1.2;
}
.dh-pill svg {
    width: 0.95rem;
    height: 0.95rem;
    flex: none;
}
.dh-pill--solid {
    background: var(--nt-base);
    color: var(--nt-on);
    box-shadow: 0 5px 12px -6px var(--nt-base);
}
.dh-pill--soft {
    background: var(--nt-tint);
    color: var(--nt-ink);
}
.dh--dark .dh-pill--soft {
    background: rgba(255, 255, 255, 0.12);
    color: #e2e8f0;
}
.dh-clock {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem;
    margin-top: 0.6rem;
    font-size: 0.8rem;
    color: #52607a;
}
.dh--dark .dh-clock {
    color: #cbd5e1;
}
.dh-clock svg {
    width: 1.05rem;
    height: 1.05rem;
    flex: none;
    color: var(--nt-base);
}
.dh-term {
    display: flex;
    flex: none;
    align-items: center;
    gap: 0.55rem;
    padding: 0.5rem 1rem;
    margin-right: 3rem;
    border-radius: 9999px;
    background: rgba(255, 255, 255, 0.92);
    border: 1px solid rgba(15, 23, 42, 0.08);
    box-shadow: 0 8px 20px -10px rgba(15, 23, 42, 0.45);
    color: #0f172a;
    font-size: 0.82rem;
}
.dh-term svg {
    width: 1rem;
    height: 1rem;
    color: var(--nt-base);
}
.dh-term-active {
    font-weight: 700;
    color: #059669;
}
.dh-term-sep {
    width: 1px;
    height: 0.9rem;
    background: rgba(15, 23, 42, 0.2);
}
.dh-term-label {
    font-weight: 700;
}
.dh--dark .dh-term {
    background: rgba(11, 18, 32, 0.85);
    border-color: rgba(255, 255, 255, 0.15);
    color: #fff;
}
.dh--dark .dh-term-active {
    color: #6ee7b7;
}
.dh--dark .dh-term-sep {
    background: rgba(255, 255, 255, 0.25);
}

@media (max-width: 900px) {
    .dh-term {
        margin-right: 0;
    }
    .dh-body {
        flex-wrap: wrap;
    }
}
@media (max-width: 640px) {
    .dh {
        flex-direction: column;
        border-radius: 1.3rem;
    }
    .dh-swoosh {
        display: none;
    }
    .dh-badge {
        width: 100%;
        border-radius: 0 0 50% 50% / 0 0 1.4rem 1.4rem;
        padding: 1rem 1rem 1.5rem;
        border-bottom: 6px solid var(--nt-light);
    }
    .dh-body {
        flex-direction: column;
        align-items: center;
        text-align: center;
        padding: 1rem 1.1rem 1.25rem;
    }
    .dh-greeting,
    .dh-pills,
    .dh-clock {
        justify-content: center;
    }
    .dh-corner,
    .dh-campus {
        display: none;
    }
}
</style>