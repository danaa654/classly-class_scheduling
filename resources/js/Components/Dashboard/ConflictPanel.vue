<script setup>
import { Link } from '@inertiajs/vue3';
import { computed, ref } from 'vue';
import Card from 'primevue/card';
import Dialog from 'primevue/dialog';
import InfoPopover from '@/Components/InfoPopover.vue';

const props = defineProps({
    conflicts: {
        type: Object,
        required: true,
        // { faculty_conflicts, faculty_conflicts_detail, room_conflicts,
        //   room_conflicts_detail, time_conflicts, time_conflicts_detail,
        //   unscheduled_subjects, major_subjects_scheduled, major_subjects_total,
        //   minor_gened_subjects_scheduled, minor_gened_subjects_total,
        //   major_subjects_by_program, minor_gened_subjects_by_program:
        //   [{ program_code, program_name, scheduled, total }]
        //   *_conflicts_detail: [{ type, section_a, subject_a, section_b,
        //   subject_b, day, time, note, open_section_id }] }
    },
    roles: {
        type: Array,
        default: () => [],
        // Drives the "what can I actually do about this" guidance in
        // each item's popover — an Admin/Registrar can create Faculty/
        // Room records directly, everyone else can only assign what
        // already exists (or submit a request), so the fix-it text is
        // tailored per role instead of giving Deans instructions they
        // can't follow.
    },
    // Optional — only used to fill the "all clear" state with a System Health
    // checklist (see below). Same objects the Scheduling Progress card gets.
    progress: { type: Object, default: null },
    scheduled: { type: Number, default: null },
    isDark: { type: Boolean, default: false },
});

// Widest capability the user's roles grant, mirroring
// DashboardService::scopeFor() on the backend — Administrator/
// Registrar can manage Faculty and Room master data directly, a
// Dean/OIC/Assistant Dean can only assign what already exists within
// their own scope (see AGENTS notes: "Dean/OIC/Assistant Dean are
// view-only for room and faculty master data but retain scheduling
// access").
const canManageMasterData = computed(() =>
    props.roles.includes('Administrator') || props.roles.includes('Registrar')
);

const isScopedRole = computed(() =>
    props.roles.some((r) => ['Dean', 'OIC', 'Assistant Dean'].includes(r))
);

// Faculty/Room/Time tiles open a "what is this conflict, exactly"
// breakdown dialog (detailKey) instead of navigating straight to the
// Section Subjects list — a bare count never says which two classes
// collided or why. Faculty Conflicts folds in Faculty Mismatch, Room
// Conflicts folds in Room Type Mismatch, and Time Conflicts folds in
// Hours Mismatch (see DashboardService::conflictSummary()), since all
// three are "something's wrong with the Faculty/Room/Time this class
// landed in", just non-blocking rather than a hard double-booking.
const items = computed(() => [
    {
        key: 'faculty_conflicts',
        label: 'Faculty Conflicts',
        icon: 'pi-user',
        detailKey: 'faculty_conflicts_detail',
        what: 'The same faculty member is placed on two classes that share a day and an overlapping time — they physically can\'t teach both. Also flags a manually-assigned faculty member who isn\'t qualified for or from the academic home of the subject they\'re teaching.',
        fix: canManageMasterData.value
            ? 'Open the affected section in Section Subjects and reassign one of the two classes to a different time or to another qualified faculty member.'
            : 'Within your scheduling access, move one of the two classes to a different time or reassign it to another available, qualified faculty member.',
    },
    {
        key: 'room_conflicts',
        label: 'Room Conflicts',
        icon: 'pi-building',
        detailKey: 'room_conflicts_detail',
        what: 'Either the same room is booked for two classes that share a day and an overlapping time, or a class sits in a room of the wrong type (a Lecture subject in a Laboratory, or vice versa).',
        fix: canManageMasterData.value
            ? 'Open the affected section in Section Subjects and move the class to a free room, a non-overlapping time, or a room of the right type.'
            : 'Move the affected class to a different available room or time within your scheduling access.',
    },
    {
        key: 'time_conflicts',
        label: 'Time Conflicts',
        icon: 'pi-clock',
        detailKey: 'time_conflicts_detail',
        what: 'Either one section has two of its own subjects scheduled at overlapping times, or a class\'s scheduled hours don\'t add up to what the subject requires per week.',
        fix: 'Open the affected section in Section Subjects and adjust the day/time so it no longer overlaps, or matches the subject\'s required weekly hours.',
    },
    {
        key: 'unscheduled_subjects',
        label: 'Unscheduled Subjects',
        icon: 'pi-calendar-times',
        what: 'A subject offering that exists in a section but hasn\'t been given a day and time yet, so it has no place in the timetable.',
        fix: 'Open Section Subjects and set a day and time for it, either manually or with Auto-Schedule.',
    },
    {
        key: 'major_subjects',
        label: 'Major Subjects',
        icon: 'pi-book',
        informational: true,
        fraction: { scheduled: 'major_subjects_scheduled', total: 'major_subjects_total' },
        byProgramKey: 'major_subjects_by_program',
        what: 'How many Major subject offerings in this scope are fully Scheduled out of the total — not a problem to fix, just progress.',
        fix: 'Tap this tile to see the breakdown per program.',
    },
    {
        key: 'minor_gened_subjects',
        label: 'Minor / GenEd Subjects',
        icon: 'pi-bookmark',
        informational: true,
        fraction: { scheduled: 'minor_gened_subjects_scheduled', total: 'minor_gened_subjects_total' },
        byProgramKey: 'minor_gened_subjects_by_program',
        what: 'How many Minor and General Education subject offerings in this scope are fully Scheduled out of the total — not a problem to fix, just progress.',
        fix: 'Tap this tile to see the breakdown per program.',
    },
]);

// Per-program breakdown dialog — opened by tapping a fraction tile
// instead of navigating straight to Section Subjects, since "12/40"
// on its own doesn't tell a Dean with several programs which one
// still needs work (e.g. CCS: BSCS/BSIT/BSCRIMFI/BSIS).
const breakdownDialogVisible = ref(false);
const breakdownDialogItem = ref(null);
const breakdownRows = computed(() => breakdownDialogItem.value
    ? (props.conflicts[breakdownDialogItem.value.byProgramKey] ?? [])
    : []);

const openBreakdown = (item) => {
    breakdownDialogItem.value = item;
    breakdownDialogVisible.value = true;
};

// Conflict-detail dialog — opened by tapping a Faculty/Room/Time
// tile. Lists every underlying issue (double-booking pairs, plus
// Room Type / Hours mismatches for the Room/Time tiles) instead of
// dropping the user straight into the full Section Subjects list.
const conflictDialogVisible = ref(false);
const conflictDialogItem = ref(null);
const conflictRows = computed(() => conflictDialogItem.value
    ? (props.conflicts[conflictDialogItem.value.detailKey] ?? [])
    : []);

const openConflictDetail = (item) => {
    conflictDialogItem.value = item;
    conflictDialogVisible.value = true;
};

// Mismatch-type rows (Room Type Mismatch / Hours Mismatch / Faculty
// Mismatch) describe only ONE class, not a colliding pair — the badge
// color also tells them apart from a hard double-booking at a glance.
const isMismatchType = (type) => type === 'Room Type Mismatch' || type === 'Hours Mismatch' || type === 'Faculty Mismatch';

// A tile either reads a single conflict count (conflicts[item.key]) or,
// for fraction tiles, conflicts[item.fraction.scheduled]. Used for the
// "everything's clear" check below — fraction/informational tiles are
// excluded, since they're progress, not problems.
const valueFor = (item) => (item.fraction ? props.conflicts[item.fraction.scheduled] : props.conflicts[item.key]);

// Informational tiles (progress, not problems) are excluded from both
// the "everything's clear" check and the red/attention styling below
// — only genuine conflicts/gaps should ever turn this panel red.
const totalIssues = computed(() =>
    items.value
        .filter((item) => !item.informational)
        .reduce((sum, item) => sum + (props.conflicts[item.key] ?? 0), 0)
);

// Only tiles that need a look (or are progress info) get a full tile; the
// checks that are fine (0) collapse into one calm "all clear" line, so the
// real problem isn't buried among five zeros.
const visibleItems = computed(() => items.value.filter((item) => item.informational || valueFor(item) > 0));
const clearItems = computed(() => items.value.filter((item) => !item.informational && !(valueFor(item) > 0)));

// SYSTEM HEALTH — shown under the green "no conflicts" banner so the card
// isn't a lone empty box when nothing needs attention. Reads the same
// progress numbers as the Scheduling Progress card.
const healthRows = computed(() => {
    const total = props.progress?.total_subjects ?? 0;
    if (!props.progress || total <= 0) return [];

    const rows = [
        {
            key: 'faculty',
            label: 'Faculty assignments',
            icon: 'pi-users',
            iconClass: 'violet',
            done: (props.progress.faculty_assigned ?? 0) >= total,
            text: (props.progress.faculty_assigned ?? 0) >= total ? 'Complete' : `${props.progress.faculty_assigned ?? 0} of ${total} assigned`,
        },
        {
            key: 'rooms',
            label: 'Room allocations',
            icon: 'pi-building',
            iconClass: 'emerald',
            done: (props.progress.rooms_assigned ?? 0) >= total,
            text: (props.progress.rooms_assigned ?? 0) >= total ? 'Complete' : `${props.progress.rooms_assigned ?? 0} of ${total} allocated`,
        },
    ];

    if (props.scheduled !== null) {
        rows.push({
            key: 'subjects',
            label: 'Subject schedules',
            icon: 'pi-book',
            iconClass: 'blue',
            done: props.scheduled >= total,
            text: `${props.scheduled} of ${total} published`,
        });
    }

    return rows;
});

const healthAllDone = computed(() => healthRows.value.every((row) => row.done));

const healthIconText = (tone) => {
    const map = {
        blue: props.isDark ? 'text-blue-400' : 'text-blue-600',
        violet: props.isDark ? 'text-violet-400' : 'text-violet-600',
        emerald: props.isDark ? 'text-emerald-400' : 'text-emerald-600',
    };
    return map[tone];
};

// MISSING FACULTIES — subjects that still have no faculty member. Derived from
// the same progress numbers the Scheduling Progress card uses.
const missingFaculty = computed(() => {
    const total = props.progress?.total_subjects ?? 0;
    if (!props.progress || total <= 0) return null;

    return { count: Math.max(0, total - (props.progress.faculty_assigned ?? 0)), total };
});

// Row rendering: tiles with a drill-down open a dialog, the rest link to Section Subjects.
const rowIs = (item) => (item.byProgramKey || item.detailKey ? 'button' : Link);
const onRowClick = (item) => {
    if (item.byProgramKey) openBreakdown(item);
    else if (item.detailKey) openConflictDetail(item);
};
// Red = a real problem, blue = progress info.
const rowTone = (item) => (!item.informational && valueFor(item) > 0 ? 'red' : 'blue');

const cardPt = computed(() => ({
    body: { class: props.isDark ? '!bg-transparent' : '' },
}));
</script>

<template>
    <div class="neu-card rounded-2xl">
        <Card
            class="!rounded-2xl !bg-transparent transition-colors duration-300"
            :pt="cardPt"
        >
        <template #title>
            <div class="flex items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                    <svg viewBox="0 0 24 24" class="ac-warn" aria-hidden="true">
                        <path d="M12 2.5 22.5 20.5H1.5L12 2.5Z" fill="#ef4444" stroke="#ef4444" stroke-width="2" stroke-linejoin="round" />
                        <rect x="11" y="9" width="2" height="6" rx="1" fill="#fff" />
                        <circle cx="12" cy="17.4" r="1.2" fill="#fff" />
                    </svg>
                    <span class="ac-title" :class="{ 'ac-title--dark': isDark }">Attention Needed</span>
                    <InfoPopover
                        title="Attention Needed"
                        :paragraphs="[
                            'Each row below is a different kind of scheduling problem. Tap the small info icon on a row to see what it means and how to fix it.',
                            isScopedRole
                                ? 'Counts here are scoped to your own college / subject area — conflicts belonging to other colleges are not shown.'
                                : 'Counts here are institution-wide, across every college.',
                        ]"
                        width="w-72"
                    />
                </div>
                <Link :href="route('scheduling.section-subjects')" class="ac-viewall" :class="{ 'ac-viewall--dark': isDark }">
                    View All
                    <i class="pi pi-arrow-right text-xs"></i>
                </Link>
            </div>
        </template>
        <template #content>
            <template v-if="totalIssues === 0">
                <div
                    class="neu-inset neu-glow flex items-center gap-3 rounded-xl px-4 py-5"
                    :style="{ '--neu-glow-color': isDark ? 'rgba(52, 211, 153, 0.25)' : 'rgba(16, 185, 129, 0.25)' }"
                >
                    <i class="pi pi-check-circle text-2xl" :class="isDark ? 'text-emerald-400' : 'text-emerald-600'"></i>
                    <p class="font-medium" :class="isDark ? 'text-emerald-300' : 'text-emerald-800'">No scheduling conflicts detected.</p>
                </div>

                <!-- System Health: fills the space while there's nothing to fix -->
                <div v-if="healthRows.length" class="mt-5">
                    <div class="mb-2 flex items-center gap-2">
                        <i class="pi pi-wave-pulse text-lg" :class="isDark ? 'text-slate-300' : 'text-slate-600'"></i>
                        <p class="text-base font-bold" :class="isDark ? 'text-white' : 'text-[#1E293B]'">System Health</p>
                    </div>

                    <div class="flex flex-col gap-2">
                        <div
                            v-for="row in healthRows"
                            :key="row.key"
                            class="neu-inset flex items-center gap-3 rounded-xl px-4 py-3"
                        >
                            <i :class="['pi', row.icon, 'text-lg', healthIconText(row.iconClass)]"></i>
                            <p class="flex-1 text-sm font-medium" :class="isDark ? 'text-slate-200' : 'text-[#1E293B]'">{{ row.label }}</p>
                            <span
                                class="inline-flex items-center gap-1.5 text-sm font-semibold"
                                :class="row.done
                                    ? (isDark ? 'text-emerald-300' : 'text-emerald-600')
                                    : (isDark ? 'text-amber-300' : 'text-amber-600')"
                            >
                                <i :class="['pi', row.done ? 'pi-check-circle' : 'pi-clock']"></i>
                                {{ row.text }}
                            </span>
                        </div>
                    </div>

                    <p
                        class="mt-4 flex items-center justify-center gap-2 border-t pt-3 text-xs"
                        :class="isDark ? 'border-white/10 text-slate-400' : 'border-slate-900/10 text-slate-500'"
                    >
                        <i :class="['pi', healthAllDone ? 'pi-check-circle text-emerald-500' : 'pi-info-circle text-amber-500']"></i>
                        {{ healthAllDone ? 'All scheduling requirements are up to date.' : 'Some assignments are still in progress.' }}
                    </p>
                </div>
            </template>

            <div v-else class="grid grid-cols-1 gap-2 sm:grid-cols-2">
                <div
                    v-for="item in visibleItems"
                    :key="item.key"
                    class="ac-row"
                    :class="[`ac-row--${rowTone(item)}`, { 'ac-row--dark': isDark }]"
                >
                    <component
                        :is="rowIs(item)"
                        :href="rowIs(item) === Link ? route('scheduling.section-subjects') : undefined"
                        :type="rowIs(item) === 'button' ? 'button' : undefined"
                        class="ac-link"
                        @click="onRowClick(item)"
                    >
                        <span class="ac-icon"><i :class="['pi', item.icon]"></i></span>
                        <span class="ac-text">
                            <span class="ac-label">{{ item.label }}</span>
                            <span class="ac-value">
                                <template v-if="item.fraction">
                                    {{ conflicts[item.fraction.scheduled] }}<small> / {{ conflicts[item.fraction.total] }}</small>
                                </template>
                                <template v-else>{{ conflicts[item.key] }}</template>
                            </span>
                        </span>
                        <i class="pi pi-chevron-right ac-chevron"></i>
                    </component>

                    <!-- Sits beside the chevron; stops the row's click from firing. -->
                    <span class="ac-info" @click.stop.prevent @mousedown.stop>
                        <InfoPopover
                            :title="item.label"
                            :paragraphs="[item.what]"
                            :bullets="[item.fix]"
                            width="w-72"
                            :aria-label="`What does ${item.label} mean?`"
                        />
                    </span>
                </div>

                <div v-if="missingFaculty && missingFaculty.count > 0" class="ac-row ac-row--amber" :class="{ 'ac-row--dark': isDark }">
                    <Link :href="route('scheduling.section-subjects')" class="ac-link">
                        <span class="ac-icon"><i class="pi pi-clock"></i></span>
                        <span class="ac-text">
                            <span class="ac-label">Missing Faculties</span>
                            <span class="ac-value">{{ missingFaculty.count }}<small> / {{ missingFaculty.total }}</small></span>
                        </span>
                        <i class="pi pi-chevron-right ac-chevron"></i>
                    </Link>
                </div>
            </div>

            <div
                v-if="totalIssues > 0 && clearItems.length"
                class="mt-4 flex flex-wrap items-center gap-2 text-xs"
                :class="isDark ? 'text-slate-400' : 'text-slate-500'"
            >
                <span class="font-medium">All clear:</span>
                <span
                    v-for="item in clearItems"
                    :key="item.key"
                    class="inline-flex items-center gap-1 rounded-full px-2.5 py-1 font-medium"
                    :class="isDark ? 'bg-emerald-400/10 text-emerald-300' : 'bg-emerald-50 text-emerald-700'"
                >
                    <i class="pi pi-check text-[10px]"></i>
                    {{ item.label }}
                </span>
            </div>

            <div class="ac-chips">
                <Link :href="route('scheduling.section-subjects')" class="ac-chip" :class="{ 'ac-chip--dark': isDark }">
                    <i class="pi pi-check"></i> Check Conflicts
                </Link>
                <Link :href="route('scheduling.rooms.grid')" class="ac-chip" :class="{ 'ac-chip--dark': isDark }">
                    <i class="pi pi-check"></i> View Schedules
                </Link>
                <Link :href="route('reports')" class="ac-chip" :class="{ 'ac-chip--dark': isDark }">
                    <i class="pi pi-check"></i> View Analytics
                </Link>
            </div>
        </template>
        </Card>

        <Dialog
            v-model:visible="breakdownDialogVisible"
            modal
            :header="breakdownDialogItem ? `${breakdownDialogItem.label} — by Program` : ''"
            class="w-full sm:!w-[28rem]"
        >
            <p class="mb-3 text-sm" :class="isDark ? 'text-slate-400' : 'text-slate-500'">
                Scheduled vs. total subject offerings, per program, within your scope.
            </p>

            <div v-if="breakdownRows.length" class="flex flex-col gap-2">
                <div
                    v-for="row in breakdownRows"
                    :key="row.program_code"
                    class="flex items-center justify-between rounded-lg px-3 py-2"
                    :class="isDark ? 'bg-white/5' : 'bg-slate-100'"
                >
                    <div>
                        <p class="font-semibold" :class="isDark ? 'text-white' : 'text-[#1E293B]'">{{ row.program_code }}</p>
                        <p class="text-xs" :class="isDark ? 'text-slate-400' : 'text-slate-500'">{{ row.program_name }}</p>
                    </div>
                    <p class="text-lg font-bold" :class="isDark ? 'text-white' : 'text-[#1E293B]'">
                        {{ row.scheduled }}<span class="text-sm font-medium" :class="isDark ? 'text-slate-400' : 'text-slate-400'"> / {{ row.total }}</span>
                    </p>
                </div>
            </div>
            <p v-else class="text-sm" :class="isDark ? 'text-slate-400' : 'text-slate-500'">
                No offerings of this type in your scope yet.
            </p>

            <template #footer>
                <Link
                    :href="route('scheduling.section-subjects')"
                    class="text-sm font-medium"
                    :class="isDark ? 'text-blue-400 hover:text-blue-300' : 'text-blue-600 hover:text-blue-700'"
                    @click="breakdownDialogVisible = false"
                >
                    Open Section Subjects →
                </Link>
            </template>
        </Dialog>

        <Dialog
            v-model:visible="conflictDialogVisible"
            modal
            :header="conflictDialogItem ? conflictDialogItem.label : ''"
            class="w-full sm:!w-[32rem]"
        >
            <p class="mb-3 text-sm" :class="isDark ? 'text-slate-400' : 'text-slate-500'">
                {{ conflictDialogItem?.what }}
            </p>

            <div v-if="conflictRows.length" class="flex max-h-[60vh] flex-col gap-2 overflow-y-auto">
                <div
                    v-for="(row, idx) in conflictRows"
                    :key="idx"
                    class="rounded-lg px-3 py-2.5"
                    :class="isDark ? 'bg-white/5' : 'bg-slate-100'"
                >
                    <div class="mb-1.5 flex items-center justify-between gap-2">
                        <span
                            class="rounded-full px-2 py-0.5 text-xs font-semibold"
                            :class="isMismatchType(row.type)
                                ? (isDark ? 'bg-amber-400/20 text-amber-300' : 'bg-amber-100 text-amber-700')
                                : (isDark ? 'bg-red-400/20 text-red-300' : 'bg-red-100 text-red-700')"
                        >
                            {{ row.type }}
                        </span>
                        <span class="text-xs" :class="isDark ? 'text-slate-400' : 'text-slate-500'">
                            {{ row.day }}<span v-if="row.day && row.time"> · </span>{{ row.time }}
                        </span>
                    </div>
                    <p class="text-sm" :class="isDark ? 'text-slate-200' : 'text-[#1E293B]'">{{ row.note }}</p>
                    <Link
                        v-if="row.open_section_id"
                        :href="route('scheduling.section-subjects.show', row.open_section_id)"
                        class="mt-1.5 inline-block text-xs font-medium"
                        :class="isDark ? 'text-blue-400 hover:text-blue-300' : 'text-blue-600 hover:text-blue-700'"
                        @click="conflictDialogVisible = false"
                    >
                        Open {{ row.section_a }} in Section Subjects →
                    </Link>
                </div>
            </div>
            <div
                v-else
                class="neu-inset flex items-center gap-3 rounded-xl px-4 py-5"
            >
                <i class="pi pi-check-circle text-xl" :class="isDark ? 'text-emerald-400' : 'text-emerald-600'"></i>
                <p class="text-sm font-medium" :class="isDark ? 'text-emerald-300' : 'text-emerald-800'">None of these detected in your scope.</p>
            </div>
        </Dialog>
    </div>
</template>

<style scoped>
.ac-warn {
    width: 1.5rem;
    height: 1.5rem;
    flex: none;
}
.ac-title {
    font-size: 1.05rem;
    font-weight: 800;
    letter-spacing: -0.01em;
    color: #1e3a8a;
}
.ac-title--dark {
    color: #fff;
}
.ac-viewall {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.3rem 0.75rem;
    border-radius: 9999px;
    font-size: 0.75rem;
    font-weight: 700;
    color: #1d4ed8;
    background: #eef4ff;
    border: 1px solid #c7dafc;
    transition: background 0.15s ease;
}
.ac-viewall:hover {
    background: #dbe8ff;
}
.ac-viewall--dark {
    color: #93c5fd;
    background: rgba(96, 165, 250, 0.12);
    border-color: rgba(96, 165, 250, 0.3);
}

/* Rows */
.ac-row {
    --tone: #ef4444;
    --tone-ink: #dc2626;
    --bg1: #fdecec;
    --bg2: #fff6f6;
    position: relative;
    overflow: hidden;
    border-radius: 0.8rem;
    border: 1px solid rgba(15, 23, 42, 0.05);
    border-left: 5px solid var(--tone);
    background: linear-gradient(90deg, var(--bg1), var(--bg2));
    box-shadow: 0 8px 16px -12px var(--tone);
    transition: transform 0.15s ease;
}
.ac-row:hover {
    transform: translateX(2px);
}
.ac-row--blue {
    --tone: #60a5fa;
    --tone-ink: #1e3a8a;
    --bg1: #e9f1fe;
    --bg2: #f6f9ff;
}
.ac-row--amber {
    --tone: #fb923c;
    --tone-ink: #1e3a8a;
    --bg1: #fff0dc;
    --bg2: #fff8ee;
}
.ac-link {
    display: flex;
    width: 100%;
    align-items: center;
    gap: 0.6rem;
    padding: 0.4rem 3.2rem 0.4rem 0.65rem;
    text-align: left;
}
.ac-icon {
    display: flex;
    flex: none;
    align-items: center;
    justify-content: center;
    width: 1.9rem;
    height: 1.9rem;
    border-radius: 9999px;
    font-size: 0.8rem;
    color: var(--tone);
    background: rgba(255, 255, 255, 0.85);
    box-shadow: 0 4px 10px -6px rgba(15, 23, 42, 0.35);
}
.ac-row--red .ac-icon {
    color: var(--tone-ink);
}
.ac-text {
    display: flex;
    min-width: 0;
    flex-direction: column;
}
.ac-label {
    font-size: 0.75rem;
    font-weight: 600;
    color: #1e293b;
}
.ac-value {
    font-size: 1rem;
    font-weight: 800;
    line-height: 1.1;
    color: #0f172a;
}
.ac-row--red .ac-value {
    color: #c81e1e;
}
.ac-value small {
    font-size: 0.78rem;
    font-weight: 500;
    color: #94a3b8;
}
.ac-chevron {
    position: absolute;
    right: 0.7rem;
    top: 50%;
    transform: translateY(-50%);
    color: #64748b;
    font-size: 0.8rem;
}
.ac-info {
    position: absolute;
    right: 1.8rem;
    top: 50%;
    z-index: 10;
    transform: translateY(-50%);
}

/* Dark rows */
.ac-row--dark {
    border-color: rgba(255, 255, 255, 0.08);
    background: linear-gradient(90deg, color-mix(in srgb, var(--tone) 18%, transparent), rgba(255, 255, 255, 0.03));
    box-shadow: none;
}
.ac-row--dark .ac-icon {
    background: rgba(255, 255, 255, 0.1);
    box-shadow: none;
}
.ac-row--dark .ac-label {
    color: #e2e8f0;
}
.ac-row--dark .ac-value,
.ac-row--dark.ac-row--red .ac-value {
    color: #fff;
}
.ac-row--dark.ac-row--red .ac-value {
    color: #fca5a5;
}
.ac-row--dark .ac-chevron {
    color: #94a3b8;
}

/* Quick-action chips */
.ac-chips {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
    margin-top: 0.6rem;
}
.ac-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.25rem 0.65rem;
    border-radius: 9999px;
    font-size: 0.7rem;
    font-weight: 600;
    color: #0f3d2e;
    background: #e8f5ee;
    border: 1px solid #cfe6da;
    transition: background 0.15s ease;
}
.ac-chip i {
    font-size: 0.68rem;
    color: #0f766e;
}
.ac-chip:hover {
    background: #d9eee3;
}
.ac-chip--dark {
    color: #a7f3d0;
    background: rgba(52, 211, 153, 0.1);
    border-color: rgba(52, 211, 153, 0.25);
}
.ac-chip--dark i {
    color: #6ee7b7;
}
/* Tighter PrimeVue card padding */
:deep(.p-card-body) {
    padding: 0.9rem 1rem;
}
:deep(.p-card-title) {
    margin-bottom: 0.6rem;
}
</style>