<script setup>
import { Head, router, usePage } from '@inertiajs/vue3';
import { ref, computed } from 'vue';
import AppLayout from '@/Layouts/AppLayout.vue';
import DataTable from 'primevue/datatable';
import Column from 'primevue/column';
import Tag from 'primevue/tag';
import FacultyWeekGrid from '@/Components/Scheduling/FacultyWeekGrid.vue';
import { useTheme } from '@/composables/useTheme';
import { useCollegeColors, collegeSoftStyle, collegeAccentVars } from '@/composables/useCollegeColors';

/**
 * MY SCHEDULE — the one page a Faculty-role login can use (see
 * MyScheduleController / RestrictFacultyRole). Read-only for schedule data:
 * the faculty record is resolved on the server from the logged-in user, so
 * nothing here can be pointed at another faculty member. The ONLY thing a
 * faculty member can change here is their own profile photo.
 *
 * Layout: no sidebar (AppLayout hides it for Faculty). The page is a hero
 * banner (photo + greeting), a stat row, a "Today" panel beside a
 * week-at-a-glance strip, then the subjects as cards / table / weekly grid.
 */
const props = defineProps({
    // null when no faculty record is linked to this login.
    faculty: { type: Object, default: null },
    workload: { type: Object, default: () => ({}) },
    placements: { type: Array, default: () => [] },
    term: { type: Object, default: null },
    schedulingWindow: { type: Object, default: () => ({}) },
});

const { theme } = useTheme();
const isDark = computed(() => theme.value === 'dark');

const view = ref('cards');
const { colorFor } = useCollegeColors();

// School logo/name uploaded in Settings -> General (shared to every page).
const page = usePage();
const schoolBranding = computed(() => page.props.schoolBranding ?? { name: null, logoUrl: null });

/* ---------- formatting helpers ---------- */
const formatTime = (time) => {
    if (!time) return '—';
    const [hour, minute] = time.split(':').map(Number);
    const period = hour >= 12 ? 'PM' : 'AM';
    const displayHour = hour % 12 === 0 ? 12 : hour % 12;
    return `${displayHour}:${String(minute).padStart(2, '0')} ${period}`;
};
const toMinutes = (hhmm) => {
    const [h, m] = (hhmm || '00:00').split(':').map(Number);
    return h * 60 + (m || 0);
};
const titleCase = (s) => (s || '').toLowerCase().replace(/(^|[\s.-])([a-z])/g, (_, a, b) => a + b.toUpperCase());

// "PANTALLANO, MA. SOCORRO V." -> "Ma. Socorro" for the greeting.
const firstName = computed(() => {
    const full = props.faculty?.full_name || '';
    const afterComma = full.includes(',') ? full.split(',')[1] : full;
    const words = titleCase(afterComma.trim()).split(/\s+/).filter((w) => w.replace('.', '').length > 1 || w.endsWith('.'));
    const trimmed = words.filter((w, i) => !(i === words.length - 1 && words.length > 1 && w.replace('.', '').length === 1));
    return trimmed.join(' ') || 'there';
});
const initials = computed(() => (props.faculty?.full_name || '?').trim().charAt(0).toUpperCase());

const now = new Date();
const greeting = now.getHours() < 12 ? 'Good morning' : now.getHours() < 18 ? 'Good afternoon' : 'Good evening';
const todayShort = now.toLocaleDateString('en-US', { weekday: 'short' }); // Mon, Tue...
const todayLong = now.toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric' });
const monthShort = now.toLocaleDateString('en-US', { month: 'short' });
const monthLong = now.toLocaleDateString('en-US', { month: 'long', year: 'numeric' });
const nowMinutes = now.getHours() * 60 + now.getMinutes();

// "Draft" is the scheduling workspace's word; to a faculty member it
// means the Registrar hasn't locked it in yet.
const statusLabel = (status) => (status === 'Scheduled' ? 'Scheduled' : 'Tentative');
const statusSeverity = (status) => (status === 'Scheduled' ? 'success' : 'warn');
const hasTentative = computed(() => props.placements.some((p) => p.status !== 'Scheduled'));
// Nametag takes the faculty's College Color (Settings -> College Colors).
const accentStyle = computed(() => collegeAccentVars(colorFor(props.faculty?.college_id)));
const termLabel = computed(() => (props.term ? [props.term.academic_year, props.term.semester].filter(Boolean).join(' · ') : null));

/* ---------- derived schedule data ---------- */
const WEEK = computed(() => (props.schedulingWindow?.available_days?.length ? props.schedulingWindow.available_days : ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']));

// One flat entry per (meeting x day) — drives Today, the week strip and hours.
const meetings = computed(() => {
    const out = [];
    props.placements.forEach((p) => {
        (p.schedules ?? []).forEach((s) => {
            if (!s.days || !s.start_time || !s.end_time) return;
            s.days
                .split(',')
                .map((d) => d.trim())
                .filter(Boolean)
                .forEach((day) => {
                    out.push({
                        key: `${s.id}-${day}`,
                        day,
                        start: s.start_time,
                        end: s.end_time,
                        startMin: toMinutes(s.start_time),
                        endMin: toMinutes(s.end_time),
                        code: p.subject_code,
                        title: p.subject_title,
                        section: p.section_code,
                        room: s.room_name || '—',
                        online: s.delivery_mode === 'online',
                        collegeId: p.college_id,
                    });
                });
        });
    });
    return out.sort((a, b) => a.startMin - b.startMin);
});

const todaysClasses = computed(() => meetings.value.filter((m) => m.day === todayShort));
const classState = (m) => (nowMinutes >= m.endMin ? 'done' : nowMinutes >= m.startMin ? 'live' : 'upcoming');

const weekHours = computed(() => {
    const mins = meetings.value.reduce((sum, m) => sum + Math.max(0, m.endMin - m.startMin), 0);
    return Math.round((mins / 60) * 10) / 10;
});

const week = computed(() =>
    WEEK.value.map((day) => ({
        day,
        isToday: day === todayShort,
        items: meetings.value.filter((m) => m.day === day),
    })),
);

/* ---------- today / next class ---------- */
const DAY_NAMES = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
const todayHours = computed(() => {
    const mins = todaysClasses.value.reduce((sum, m) => sum + Math.max(0, m.endMin - m.startMin), 0);
    return Math.round((mins / 60) * 10) / 10;
});
const startsIn = (m) => {
    const d = Math.max(0, m.startMin - nowMinutes);
    return d >= 60 ? `in ${Math.floor(d / 60)}h ${d % 60}m` : `in ${d} min`;
};
const unitsLeft = computed(() => Math.max(0, Math.round(((props.workload?.max ?? 0) - (props.workload?.current ?? 0)) * 10) / 10));
const todayOpen = ref(true);
const stats = computed(() => [
    { key: 'subjects', label: 'Subjects', value: props.workload?.assigned_subjects ?? 0, note: 'assigned this term', tone: 'blue' },
    { key: 'hours', label: 'Hours / week', value: weekHours.value, note: 'of contact time', tone: 'purple' },
    { key: 'today', label: 'Classes today', value: todaysClasses.value.length, note: todayShort, tone: 'green' },
]);
const liveProgress = (m) => Math.round(Math.min(100, Math.max(0, ((nowMinutes - m.startMin) / Math.max(1, m.endMin - m.startMin)) * 100)));
const minutesLeft = (m) => {
    const left = Math.max(0, m.endMin - nowMinutes);
    return left >= 60 ? `${Math.floor(left / 60)}h ${left % 60}m` : `${left} min`;
};
// Next class that hasn't started yet (later today, or the next day that has one).
const nextClass = computed(() => {
    const todayIdx = now.getDay();
    for (let off = 0; off < 7; off++) {
        const day = DAY_NAMES[(todayIdx + off) % 7];
        const list = meetings.value.filter((m) => m.day === day && (off > 0 || m.startMin > nowMinutes));
        if (list.length) return { ...list[0], when: off === 0 ? 'Today' : off === 1 ? 'Tomorrow' : day };
    }
    return null;
});

/* ---------- weekly timetable ---------- */
// Classes are placed by their real start/end minutes. Overlapping classes on a
// day share the column side by side instead of hiding each other.
const HOUR_PX = 48;
const timetable = computed(() => {
    const days = WEEK.value;
    const inWeek = meetings.value.filter((m) => days.includes(m.day));
    if (!inWeek.length) return null;

    let start = Math.floor(Math.min(...inWeek.map((m) => m.startMin)) / 60) * 60 - 60;
    let end = Math.ceil(Math.max(...inWeek.map((m) => m.endMin)) / 60) * 60 + 60;
    start = Math.max(0, start);
    end = Math.min(24 * 60, end);
    if (end - start < 300) end = Math.min(24 * 60, start + 300);
    const px = HOUR_PX / 60;

    const layout = (items) => {
        const out = [];
        let cluster = [];
        let clusterEnd = 0;
        let laneEnds = [];
        const flush = () => {
            cluster.forEach((c) => (c.lanes = laneEnds.length));
            out.push(...cluster);
            cluster = [];
            laneEnds = [];
        };
        items.forEach((m) => {
            if (cluster.length && m.startMin >= clusterEnd) flush();
            let lane = laneEnds.findIndex((e) => e <= m.startMin);
            if (lane < 0) {
                lane = laneEnds.length;
                laneEnds.push(0);
            }
            laneEnds[lane] = m.endMin;
            clusterEnd = Math.max(clusterEnd, m.endMin);
            cluster.push({
                ...m,
                lane,
                lanes: 1,
                top: (m.startMin - start) * px,
                height: Math.max((m.endMin - m.startMin) * px, 24),
                live: m.day === todayShort && classState(m) === 'live',
            });
        });
        flush();
        return out;
    };

    const hours = [];
    for (let t = start; t <= end; t += 60) hours.push({ t, top: (t - start) * px, label: formatTime(`${Math.floor(t / 60)}:00`).replace(':00', '') });

    // Calendar dates of this week (Sun-start), so each column shows its day number.
    const weekStart = new Date(now.getFullYear(), now.getMonth(), now.getDate() - now.getDay());
    const dateOf = (day) => new Date(weekStart.getFullYear(), weekStart.getMonth(), weekStart.getDate() + Math.max(0, DAY_NAMES.indexOf(day)));
    const cols = days.map((day) => ({
        day,
        date: dateOf(day).getDate(),
        isToday: day === todayShort,
        blocks: layout(inWeek.filter((m) => m.day === day)),
    }));
    const short = (d) => d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });

    return {
        height: (end - start) * px,
        hours,
        cols,
        rangeLabel: `${hours[0].label} – ${hours[hours.length - 1].label}`,
        rangeText: `${short(dateOf(days[0]))} – ${short(dateOf(days[days.length - 1]))}`,
        nowTop: nowMinutes >= start && nowMinutes <= end ? (nowMinutes - start) * px : null,
    };
});

/* ---------- load ring ---------- */
const loadBarColor = computed(() => {
    switch (props.workload?.status) {
        case 'overloaded':
            return '#ef4444';
        case 'high':
            return '#f59e0b';
        default:
            return '#10b981';
    }
});
const RING_R = 34;
const RING_C = 2 * Math.PI * RING_R;
const ringOffset = computed(() => RING_C * (1 - Math.min(props.workload?.percent ?? 0, 100) / 100));

/* ---------- profile photo (faculty can only change their own) ---------- */
const photoInput = ref(null);
const photoError = ref('');
const uploading = ref(false);

const pickPhoto = () => photoInput.value?.click();
const onPhotoChosen = (event) => {
    const file = event.target.files?.[0];
    event.target.value = '';
    if (!file) return;
    photoError.value = '';
    if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type)) {
        photoError.value = 'Please choose a JPG, PNG or WebP image.';
        return;
    }
    if (file.size > 2 * 1024 * 1024) {
        photoError.value = 'That photo is over 2 MB. Please choose a smaller one.';
        return;
    }
    uploading.value = true;
    router.post(
        route('my-schedule.photo.update'),
        { photo: file },
        {
            forceFormData: true,
            preserveScroll: true,
            onError: (errors) => {
                photoError.value = errors.photo || 'Upload failed. Please try again.';
            },
            onFinish: () => {
                uploading.value = false;
            },
        },
    );
};
const removePhoto = () => {
    photoError.value = '';
    router.delete(route('my-schedule.photo.destroy'), { preserveScroll: true });
};

/* ---------- welcome-page backdrop ---------- */
// Same look as the Welcome page hero: campus photo under a sky-blue wash,
// soft rings/dots, drifting fireflies and a wave at the bottom. Fixed behind
// the page, so content scrolls over it. Randomized per load like Welcome.
const fireflies = Array.from({ length: 22 }, (_, i) => ({
    id: i,
    left: Math.random() * 100,
    top: Math.random() * 100,
    size: 2 + Math.random() * 3,
    duration: 7 + Math.random() * 8,
    delay: -Math.random() * 12,
    drift: (Math.random() > 0.5 ? 1 : -1) * (20 + Math.random() * 40),
}));

/* ---------- hover spotlight ---------- */
// One delegated handler: tells the hovered card where the cursor is, so its
// CSS spotlight (see .fx-card / .fx-lift below) can follow the pointer.
const onFxMove = (event) => {
    const card = event.target.closest?.('.fx-card, .fx-lift');
    if (!card) return;
    const rect = card.getBoundingClientRect();
    card.style.setProperty('--mx', `${event.clientX - rect.left}px`);
    card.style.setProperty('--my', `${event.clientY - rect.top}px`);
};

/* ---------- print my schedule ---------- */
// Prints ONLY what the faculty is looking at: Weekly grid -> the colored
// timetable, Table -> the subject table, Cards -> the subject cards. Built as
// a clean print-only page in a hidden iframe (always light, so dark mode
// doesn't waste ink) and sent to the browser's print dialog. Uses only data
// this page already has, so she can only ever print her own schedule.
const escapeHtml = (v) => String(v ?? '').replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[c]);
const minutesLabel = (min) => formatTime(`${Math.floor(min / 60)}:${min % 60}`);
const cssOf = (style) =>
    Object.entries(style)
        .map(([k, v]) => `${k.replace(/[A-Z]/g, (ch) => `-${ch.toLowerCase()}`)}:${v}`)
        .join(';');
// Same College Colors as the on-screen grid, always in the light (print) palette.
const softCss = (collegeId) => cssOf(collegeSoftStyle(colorFor(collegeId), false));

const buildGridHtml = () => {
    const days = WEEK.value;
    const step = props.schedulingWindow?.interval_minutes || 30;
    const inWeek = meetings.value.filter((m) => days.includes(m.day));
    const windowStart = toMinutes(props.schedulingWindow?.start_time || '07:00');
    const windowEnd = toMinutes(props.schedulingWindow?.end_time || '17:00');
    const gridStart = Math.floor(Math.min(windowStart, ...inWeek.map((m) => m.startMin)) / step) * step;
    const gridEnd = Math.ceil(Math.max(windowEnd, ...inWeek.map((m) => m.endMin)) / step) * step;
    const rowCount = Math.max(1, Math.round((gridEnd - gridStart) / step));

    // Per day: group meetings that overlap into one block so none get lost.
    const clustersByDay = days.map((day) => {
        const blocks = inWeek
            .filter((m) => m.day === day)
            .map((m) => {
                const s0 = Math.floor((m.startMin - gridStart) / step);
                return { m, s: s0, e: Math.max(Math.ceil((m.endMin - gridStart) / step), s0 + 1) };
            })
            .sort((a, b) => a.s - b.s);
        const clusters = [];
        blocks.forEach((b) => {
            const last = clusters[clusters.length - 1];
            if (last && b.s < last.e) {
                last.items.push(b);
                last.e = Math.max(last.e, b.e);
            } else {
                clusters.push({ s: b.s, e: b.e, items: [b] });
            }
        });
        return clusters;
    });

    const blockHtml = (m, extraClass, style) =>
        `<div class="blk ${extraClass}" style="${style}"><strong>${escapeHtml(m.title || m.code)}</strong><br>${escapeHtml(m.section)}<br>${escapeHtml(m.online ? 'Online' : m.room)}<br><span class="t">${escapeHtml(formatTime(m.start))} – ${escapeHtml(formatTime(m.end))}</span></div>`;

    const skip = days.map(() => 0);
    let rowsHtml = '';
    for (let r = 0; r < rowCount; r++) {
        let cells = `<th class="time">${escapeHtml(minutesLabel(gridStart + r * step))}</th>`;
        days.forEach((_, di) => {
            if (skip[di] > 0) {
                skip[di]--;
                return;
            }
            const cluster = clustersByDay[di].find((c) => c.s === r);
            if (!cluster) {
                cells += '<td></td>';
                return;
            }
            skip[di] = cluster.e - cluster.s - 1;
            const single = cluster.items.length === 1;
            const first = cluster.items[0].m;
            // One class: the cell itself takes the college color (fills the whole block).
            // Overlapping classes: each one gets its own colored box inside the cell.
            const cellStyle = single ? `${softCss(first.collegeId)}${first.online ? ';border-style:dashed' : ''}` : '';
            const inner = cluster.items.map(({ m }) => blockHtml(m, single ? '' : 'multi', single ? '' : softCss(m.collegeId))).join('');
            cells += `<td class="cls" rowspan="${cluster.e - cluster.s}" style="${cellStyle}">${inner}</td>`;
        });
        rowsHtml += `<tr>${cells}</tr>`;
    }

    return `<table class="grid">
        <thead><tr><th></th>${days.map((d) => `<th>${escapeHtml(d)}</th>`).join('')}</tr></thead>
        <tbody>${rowsHtml}</tbody>
    </table>`;
};

const scheduleOf = (p) => (p.schedules ?? []).filter((x) => x.days);
const whenOf = (x) => `${escapeHtml(x.days)} &middot; ${escapeHtml(formatTime(x.start_time))} – ${escapeHtml(formatTime(x.end_time))}`;
const whereOf = (x) => escapeHtml(x.delivery_mode === 'online' ? 'Online' : x.room_name || '—');

const buildTableHtml = () => {
    const rows = props.placements
        .map((p) => {
            const sched = scheduleOf(p);
            return `<tr>
                <td><strong>${escapeHtml(p.subject_code)}</strong><br>${escapeHtml(p.subject_title)}</td>
                <td>${escapeHtml(p.section_code)}</td>
                <td>${sched.length ? sched.map(whenOf).join('<br>') : 'Not yet scheduled'}</td>
                <td>${sched.length ? sched.map(whereOf).join('<br>') : '—'}</td>
                <td>${escapeHtml(p.load)} ${escapeHtml(props.workload?.unit_label ?? '')}</td>
                <td>${escapeHtml(statusLabel(p.status))}</td>
            </tr>`;
        })
        .join('');
    return `<table class="list">
        <thead><tr><th>Subject</th><th>Section</th><th>Schedule</th><th>Room</th><th>Load</th><th>Status</th></tr></thead>
        <tbody>${rows}</tbody>
    </table>`;
};

const buildCardsHtml = () =>
    `<div class="cards">${props.placements
        .map((p) => {
            const sched = scheduleOf(p);
            const lines = sched.length
                ? sched.map((x) => `<div class="ln">${whenOf(x)}<br><span class="rm">${whereOf(x)}</span></div>`).join('')
                : '<div class="ln">Not yet scheduled</div>';
            return `<div class="card" style="border-left-color:${p.status === 'Scheduled' ? '#10b981' : '#f59e0b'}">
                <div class="code">${escapeHtml(p.subject_code)} <span class="st">${escapeHtml(statusLabel(p.status))}</span></div>
                <div class="ttl">${escapeHtml(p.subject_title)}</div>
                <div class="chips">${escapeHtml(p.section_code)} &nbsp;|&nbsp; ${escapeHtml(p.load)} ${escapeHtml(props.workload?.unit_label ?? '')}</div>
                ${lines}
            </div>`;
        })
        .join('')}</div>`;

const printSchedule = () => {
    if (!props.faculty || !props.placements.length) return;

    const mode = view.value;
    const heading = mode === 'grid' ? 'Weekly timetable' : 'Assigned subjects';
    const body = mode === 'grid' ? buildGridHtml() : mode === 'table' ? buildTableHtml() : buildCardsHtml();

    // Absolute URL so the hidden print frame can always load the uploaded logo.
    const logoSrc = new URL(schoolBranding.value.logoUrl || '/logo.png', window.location.origin).href;
    const appLogoSrc = new URL('/logo.png', window.location.origin).href; // CLASSLY logo, right side
    const schoolName = schoolBranding.value.name || 'Professional Academy of the Philippines';
    const printedOn = new Date().toLocaleString('en-US', { dateStyle: 'long', timeStyle: 'short' });
    const meta = [props.faculty.college || 'General Education', props.faculty.employment_type, termLabel.value].filter(Boolean).map(escapeHtml).join(' &nbsp;|&nbsp; ');

    const html = `<!doctype html><html><head><meta charset="utf-8"><title>Schedule - ${escapeHtml(props.faculty.full_name)}</title>
<style>
    @page { size: A4 landscape; margin: 10mm; }
    * { box-sizing: border-box; }
    body { font-family: Arial, Helvetica, sans-serif; color: #0f172a; font-size: 11px; margin: 0; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    .head { display: flex; align-items: center; gap: 12px; border-bottom: 2px solid #1e3a8a; padding-bottom: 8px; margin-bottom: 10px; }
    .head img { height: 52px; width: 52px; object-fit: contain; }
    .head img.app { height: 44px; width: 44px; }
    .head .school { font-size: 11px; letter-spacing: .06em; text-transform: uppercase; color: #475569; }
    .head h1 { margin: 2px 0; font-size: 18px; color: #1e3a8a; }
    .head .who { font-size: 13px; font-weight: bold; }
    .head .meta { font-size: 10.5px; color: #475569; margin-top: 2px; }
    .stats { margin-left: auto; text-align: right; font-size: 10.5px; color: #475569; }
    h2 { font-size: 12px; margin: 12px 0 5px; color: #1e3a8a; }
    table { width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid #94a3b8; padding: 3px 5px; vertical-align: top; text-align: left; }
    thead th { background: #e2e8f0; text-align: center; }
    .grid { table-layout: fixed; }
    .grid td { height: 18px; }
    .grid th.time { width: 84px; background: #f1f5f9; font-weight: normal; font-size: 9.5px; white-space: nowrap; }
    .grid td.cls { border-width: 1.5px; font-size: 9.5px; line-height: 1.3; padding: 2px 4px; }
    .grid td.cls .blk strong { font-size: 10px; }
    .blk .t { opacity: .85; }
    .blk.multi { border: 1px solid; border-radius: 3px; padding: 2px 3px; margin-bottom: 2px; }
    .list thead th { text-align: left; }
    .list tr { page-break-inside: avoid; }
    .cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .card { border: 1px solid #cbd5e1; border-left: 5px solid #10b981; border-radius: 6px; padding: 6px 8px; page-break-inside: avoid; }
    .card .code { font-size: 13px; font-weight: bold; }
    .card .st { float: right; font-size: 9px; font-weight: bold; color: #475569; }
    .card .ttl { color: #475569; font-size: 10px; margin-bottom: 3px; }
    .card .chips { font-size: 10px; font-weight: bold; margin-bottom: 3px; }
    .card .ln { margin-top: 3px; }
    .card .rm { color: #475569; font-size: 10px; }
    .note { margin-top: 8px; font-size: 10px; color: #475569; }
    .foot { margin-top: 10px; font-size: 9.5px; color: #64748b; display: flex; justify-content: space-between; }
</style></head><body>
    <div class="head">
        <img src="${escapeHtml(logoSrc)}" alt="">
        <div>
            <div class="school">${escapeHtml(schoolName)}</div>
            <h1>Faculty Schedule</h1>
            <div class="who">${escapeHtml(props.faculty.full_name)}</div>
            <div class="meta">${meta}</div>
        </div>
        <div class="stats">${escapeHtml(props.workload?.assigned_subjects ?? props.placements.length)} subject(s)<br>${escapeHtml(weekHours.value)} hours / week</div>
        <img class="app" src="${escapeHtml(appLogoSrc)}" alt="CLASSLY">
    </div>

    <h2>${heading}</h2>
    ${body}
    ${hasTentative.value ? '<div class="note">Subjects marked <strong>Tentative</strong> have not been locked in yet and may still change.</div>' : ''}
    <div class="foot"><span>Generated by CLASSLY</span><span>Printed on ${escapeHtml(printedOn)}</span></div>
</body></html>`;

    const frame = document.createElement('iframe');
    frame.setAttribute('aria-hidden', 'true');
    frame.style.cssText = 'position:fixed;right:0;bottom:0;width:0;height:0;border:0;visibility:hidden;';
    const previousTitle = document.title;
    const cleanup = () => {
        document.title = previousTitle;
        frame.remove();
    };
    frame.onload = () => {
        const w = frame.contentWindow;
        if (!w) return cleanup();
        document.title = `Schedule - ${props.faculty.full_name}`;
        w.onafterprint = cleanup;
        w.focus();
        w.print();
        setTimeout(() => frame.isConnected && cleanup(), 120000);
    };
    frame.srcdoc = html;
    document.body.appendChild(frame);
};

/* ---------- styling ---------- */
// Dark mode uses the same frosted dark glass as the Assigned-subjects panel so
// every card stays readable over the campus photo backdrop.
const cardClass = computed(() => (isDark.value ? 'border-white/10 bg-[#0B1220]/60 shadow-xl shadow-black/20 backdrop-blur-xl' : 'border-slate-200 bg-white'));
// Solid white sheet (navy in dark mode) used by the Today and stats cards, so they stay crisp over the campus photo.
const glassClass = computed(() => (isDark.value ? 'border-white/10 bg-[#0B1220]/92 shadow-xl shadow-black/30' : 'border-slate-200/80 bg-white shadow-lg shadow-sky-900/10'));
const mutedClass = computed(() => (isDark.value ? 'text-slate-400' : 'text-slate-500'));
</script>

<template>
    <Head title="My Schedule" />

    <AppLayout>
        <!-- BACKDROP — mirrors the Welcome page hero (see Welcome.vue) -->
        <div
            class="pointer-events-none fixed inset-0 -z-10 overflow-hidden bg-gradient-to-br"
            :class="isDark ? 'from-[#075985] via-[#0369A1] to-[#0284C7]' : 'from-[#7DD3FC] via-[#38BDF8] to-[#0284C7]'"
            aria-hidden="true"
        >
            <img :src="isDark ? '/bg-dark.png' : '/bg.png'" alt="" class="h-full w-full object-cover object-[right_bottom]" />
            <div
                class="absolute inset-0 bg-gradient-to-r"
                :class="isDark ? 'from-[#075985]/90 via-[#0369A1]/50 to-[#0B1220]/25' : 'from-[#1D9BF0]/70 via-[#38BDF8]/25 to-transparent'"
            ></div>
            <div v-if="isDark" class="absolute inset-0 bg-[#0B1220]/30"></div>

            <!-- rings, dots, diamond -->
            <div class="absolute -left-10 top-24 h-16 w-16 rounded-full border-4 border-white/30"></div>
            <div class="absolute left-16 top-16 h-10 w-10 rounded-full bg-white/15"></div>
            <div class="absolute right-[18%] top-24 h-8 w-8 rounded-full bg-white/20"></div>
            <div class="absolute bottom-40 right-[8%] h-24 w-24 rounded-full border-4 border-white/25"></div>
            <div class="absolute bottom-10 left-1/3 h-6 w-6 rotate-45 bg-white/20"></div>
            <svg class="absolute right-6 top-28 h-24 w-24 text-white/25 lg:right-16" viewBox="0 0 60 60" fill="currentColor">
                <circle v-for="n in 16" :key="n" :cx="(n % 4) * 16 + 4" :cy="Math.floor(n / 4) * 16 + 4" r="2" />
            </svg>

            <!-- fireflies: amber in dark mode, green in light mode -->
            <span
                v-for="fly in fireflies"
                :key="'fly-' + fly.id"
                class="firefly"
                :class="{ 'firefly--green': !isDark }"
                :style="{
                    left: fly.left + '%',
                    top: fly.top + '%',
                    width: fly.size + 'px',
                    height: fly.size + 'px',
                    animationDuration: fly.duration + 's',
                    animationDelay: fly.delay + 's',
                    '--drift': fly.drift + 'px',
                }"
            />

            <!-- wave along the bottom -->
            <svg class="absolute bottom-0 left-0 block w-full" viewBox="0 0 1440 160" preserveAspectRatio="none" style="height: clamp(70px, 11vw, 150px)">
                <path :fill="isDark ? 'rgba(11,18,32,0.45)' : 'rgba(255,255,255,0.5)'" d="M0,70 C180,10 340,30 520,70 C700,110 840,60 1020,30 C1200,0 1340,30 1440,60 L1440,160 L0,160 Z" />
                <path :fill="isDark ? '#0B1220' : '#F2F2F2'" d="M0,110 C150,60 300,70 460,100 C640,135 760,150 940,115 C1120,80 1280,60 1440,95 L1440,160 L0,160 Z" />
            </svg>
        </div>

        <div class="mx-auto w-full max-w-6xl pb-24" :class="isDark ? 'dark-scope' : ''" @pointermove="onFxMove">
            <!-- No faculty record linked to this login -->
            <div v-if="!faculty" class="rounded-2xl border p-8 text-center" :class="cardClass">
                <i class="pi pi-user-minus text-3xl" :class="mutedClass"></i>
                <h1 class="mt-3 text-lg font-semibold">No faculty profile is linked to this account</h1>
                <p class="mt-1 text-sm" :class="mutedClass">
                    Please contact the Registrar's office so they can link your account to your faculty record.
                </p>
            </div>

            <template v-else>
                <!-- HERO — nametag: photo badge on the left, greeting + details on the right -->
                <section class="nt" :class="{ 'nt--dark': isDark }" :style="accentStyle">
                    <div class="nt-campus" aria-hidden="true"></div>
                    <div class="nt-corner" aria-hidden="true"></div>
                    <div class="nt-swoosh" aria-hidden="true"></div>

                    <!-- Badge: profile photo with upload (faculty can only change their own) -->
                    <div class="nt-badge">
                        <div class="nt-badge-inner">
                            <button
                                type="button"
                                class="nt-photo group"
                                :aria-label="faculty.photo_url ? 'Change profile photo' : 'Upload profile photo'"
                                :disabled="uploading"
                                @click="pickPhoto"
                            >
                                <img v-if="faculty.photo_url" :src="faculty.photo_url" alt="Your profile photo" class="nt-photo-img" />
                                <span v-else class="nt-photo-initial">{{ initials }}</span>
                                <span class="nt-photo-overlay" :class="{ 'nt-photo-overlay--on': uploading }">
                                    <i :class="uploading ? 'pi pi-spin pi-spinner' : 'pi pi-camera'" class="text-lg"></i>
                                    {{ uploading ? 'Uploading…' : faculty.photo_url ? 'Change photo' : 'Add photo' }}
                                </span>
                            </button>
                            <input ref="photoInput" type="file" accept="image/png,image/jpeg,image/webp" class="hidden" @change="onPhotoChosen" />
                            <button v-if="faculty.photo_url" type="button" class="nt-remove" @click="removePhoto">Remove photo</button>
                        </div>
                    </div>

                    <div class="nt-body">
                        <div class="nt-date">
                            <svg class="nt-date-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                                <rect x="3" y="4.5" width="18" height="16.5" rx="3" />
                                <path d="M3 10h18M8 2.5v4M16 2.5v4" />
                            </svg>
                            <span>{{ todayLong }}</span>
                            <span class="nt-date-line"></span>
                        </div>

                        <h1 class="nt-greeting">{{ greeting }}, {{ firstName }}!</h1>
                        <p class="nt-name">{{ faculty.full_name }}</p>

                        <div class="nt-pills">
                            <span class="nt-pill nt-pill--soft">
                                <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 3 1 9l11 6 9-4.9V17h2V9L12 3Zm-6 9.2v3.6c0 1.7 2.7 3.2 6 3.2s6-1.5 6-3.2v-3.6l-6 3.3-6-3.3Z" /></svg>
                                {{ faculty.college || 'General Education' }}
                            </span>
                            <span v-if="faculty.employment_type" class="nt-pill nt-pill--soft">
                                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="9" /><path d="M12 7v5l3 2" /></svg>
                                {{ faculty.employment_type }}
                            </span>
                            <span v-if="termLabel" class="nt-pill nt-pill--solid">
                                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4.5" width="18" height="16.5" rx="3" /><path d="M3 10h18M8 2.5v4M16 2.5v4" /></svg>
                                {{ termLabel }}
                            </span>
                        </div>
                        <p v-if="photoError" class="nt-error">{{ photoError }}</p>
                    </div>
                </section>

                <!-- TODAY (focus card) + STATS — playful pastel style -->
                <div class="mb-5 grid grid-cols-1 gap-4 lg:grid-cols-[1.45fr_1fr]">
                    <section class="pz-today relative" :class="{ 'pz--dark': isDark }">
                        <!-- decorations -->
                        <svg class="pointer-events-none absolute left-[34%] top-1 hidden h-6 w-[38%] sm:block" viewBox="0 0 240 24" preserveAspectRatio="none" fill="none" aria-hidden="true">
                            <path d="M0 14 C 30 0, 70 24, 110 10 S 190 2, 240 12" stroke="#fcd34d" stroke-width="3" stroke-linecap="round" />
                        </svg>
                        <svg class="pz-spark pointer-events-none absolute left-[27%] top-3 h-4 w-4" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 0 14.5 9.5 24 12 14.5 14.5 12 24 9.5 14.5 0 12 9.5 9.5Z" /></svg>
                        <svg class="pz-spark pointer-events-none absolute -left-1 top-[55%] h-3.5 w-3.5" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 0 14.5 9.5 24 12 14.5 14.5 12 24 9.5 14.5 0 12 9.5 9.5Z" /></svg>

                        <div class="relative flex items-center justify-between gap-3">
                            <div class="flex items-center gap-3">
                                <!-- calendar + clock illustration -->
                                <svg class="h-14 w-14 shrink-0" viewBox="0 0 64 64" aria-hidden="true">
                                    <defs>
                                        <linearGradient id="pzCalTop" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#60a5fa" /><stop offset="1" stop-color="#2563eb" /></linearGradient>
                                    </defs>
                                    <rect x="6" y="10" width="46" height="44" rx="9" fill="#fff" stroke="#93c5fd" stroke-width="2.5" />
                                    <path d="M6 22v-3a9 9 0 0 1 9-9h28a9 9 0 0 1 9 9v3Z" fill="url(#pzCalTop)" />
                                    <rect x="16" y="4" width="5" height="12" rx="2.5" fill="#1d4ed8" /><rect x="37" y="4" width="5" height="12" rx="2.5" fill="#1d4ed8" />
                                    <circle cx="44" cy="44" r="15" fill="#fff" stroke="#3b82f6" stroke-width="3" />
                                    <path d="M44 35v9l6 3.5" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
                                </svg>
                                <div>
                                    <h2 class="pz-title text-xl font-extrabold leading-tight">Today</h2>
                                    <p class="text-xs" :class="mutedClass">{{ todayLong }}</p>
                                </div>
                            </div>
                            <button type="button" class="pz-chip" :aria-expanded="todayOpen" @click="todayOpen = !todayOpen">
                                {{ todaysClasses.length }} {{ todaysClasses.length === 1 ? 'class' : 'classes' }}<template v-if="todaysClasses.length"> · {{ todayHours }} {{ todayHours === 1 ? 'hr' : 'hrs' }}</template>
                                <svg viewBox="0 0 12 12" class="h-3 w-3 transition-transform" :class="todayOpen ? '' : '-rotate-90'" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m2.5 4.5 3.5 3.5 3.5-3.5" /></svg>
                            </button>
                        </div>

                        <div v-show="todayOpen" class="relative mt-4">
                            <!-- no class today -->
                            <div v-if="!todaysClasses.length" class="pz-empty flex items-center gap-4 rounded-2xl p-5">
                                <span class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-amber-300/40 text-amber-500"><i class="pi pi-sun text-xl"></i></span>
                                <div>
                                    <p class="font-semibold">No classes today — enjoy your day!</p>
                                    <p class="text-xs" :class="mutedClass">{{ nextClass ? 'Your next class is below.' : 'Nothing else is scheduled this week.' }}</p>
                                </div>
                            </div>

                            <ul v-else class="space-y-2.5">
                                <li v-for="m in todaysClasses" :key="m.key">
                                    <!-- live class -->
                                    <div v-if="classState(m) === 'live'" class="pz-live flex items-center gap-4 rounded-2xl p-4">
                                        <div class="shrink-0 pr-4 text-center pz-divider">
                                            <p class="whitespace-nowrap text-xl font-extrabold leading-none text-emerald-600">{{ minutesLeft(m) }}</p>
                                            <p class="mt-1.5 flex items-center justify-center gap-1 text-[10px] font-bold uppercase tracking-wider" :class="mutedClass">
                                                left
                                                <svg viewBox="0 0 16 16" class="h-3 w-3 text-emerald-500" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><circle cx="8" cy="8" r="6" /><path d="M8 4.5V8l2.2 1.4" /></svg>
                                            </p>
                                        </div>
                                        <div class="min-w-0 flex-1">
                                            <p class="truncate text-base font-bold">{{ m.code }} <span class="font-normal" :class="mutedClass">· {{ m.section }}</span></p>
                                            <p class="mt-0.5 flex flex-wrap items-center gap-x-3 text-xs" :class="mutedClass">
                                                <span class="inline-flex items-center gap-1"><i class="pi pi-clock text-[10px]"></i>{{ formatTime(m.start) }} – {{ formatTime(m.end) }}</span>
                                                <span class="inline-flex items-center gap-1"><i :class="m.online ? 'pi pi-video' : 'pi pi-map-marker'" class="text-[10px]"></i>{{ m.online ? 'Online' : m.room }}</span>
                                            </p>
                                            <div class="mt-2 h-2 overflow-hidden rounded-full bg-emerald-200/70">
                                                <div class="h-full rounded-full bg-gradient-to-r from-emerald-400 to-emerald-500" :style="{ width: liveProgress(m) + '%' }"></div>
                                            </div>
                                        </div>
                                        <span class="relative shrink-0 self-start">
                                            <span class="block rounded-full bg-emerald-500 px-3.5 py-1.5 text-[11px] font-extrabold uppercase tracking-wide text-white shadow-md shadow-emerald-500/40">Now</span>
                                            <svg class="absolute -right-2 -top-2 h-4 w-4 text-emerald-500" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><path d="M8 1v3M13.5 3l-2 2.2M15 8h-3" /></svg>
                                        </span>
                                    </div>

                                    <!-- upcoming / finished class -->
                                    <div v-else class="pz-row flex items-center gap-3 rounded-2xl px-3 py-2.5" :class="classState(m) === 'done' ? 'opacity-55' : ''" :style="{ borderLeftColor: colorFor(m.collegeId) }">
                                        <div class="w-[4.75rem] shrink-0 text-xs font-bold leading-tight">
                                            {{ formatTime(m.start) }}<br /><span class="font-medium" :class="mutedClass">to {{ formatTime(m.end) }}</span>
                                        </div>
                                        <div class="min-w-0 flex-1">
                                            <p class="truncate text-sm font-bold">{{ m.code }} <span class="font-normal" :class="mutedClass">· {{ m.section }}</span></p>
                                            <p class="truncate text-xs" :class="mutedClass"><i :class="m.online ? 'pi pi-video' : 'pi pi-map-marker'" class="mr-1 text-[10px]"></i>{{ m.online ? 'Online' : m.room }}</p>
                                        </div>
                                        <span class="shrink-0 text-[10px] font-semibold uppercase" :class="mutedClass">{{ classState(m) === 'done' ? 'Done' : startsIn(m) }}</span>
                                    </div>
                                </li>
                            </ul>
                        </div>

                        <!-- next up -->
                        <div v-if="nextClass" class="pz-next relative mt-3 flex flex-wrap items-center gap-x-3 gap-y-1 rounded-2xl px-4 py-3">
                            <svg class="h-9 w-9 shrink-0" viewBox="0 0 36 36" aria-hidden="true">
                                <defs><linearGradient id="pzOr" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#fbbf24" /><stop offset="1" stop-color="#f59e0b" /></linearGradient></defs>
                                <circle cx="18" cy="18" r="16" fill="url(#pzOr)" />
                                <circle cx="18" cy="18" r="11.5" fill="#fff" />
                                <path d="M18 11.5V18l4.5 2.6" fill="none" stroke="#f59e0b" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />
                            </svg>
                            <div class="min-w-0 flex-1">
                                <p class="text-[10px] font-extrabold uppercase tracking-wider text-orange-500">Next up</p>
                                <p class="text-sm font-bold sm:truncate">{{ nextClass.when }} · {{ formatTime(nextClass.start) }} – {{ formatTime(nextClass.end) }}</p>
                            </div>
                            <div class="min-w-0 basis-full pl-12 text-xs sm:basis-auto sm:pl-0 sm:text-right">
                                <p class="truncate font-bold">{{ nextClass.code }} · {{ nextClass.section }}</p>
                                <p class="truncate" :class="mutedClass">{{ nextClass.online ? 'Online' : nextClass.room }}</p>
                            </div>
                        </div>
                    </section>

                    <!-- stats: pastel tiles with illustrated icons -->
                    <div class="grid grid-cols-2 gap-3" :class="{ 'pz--dark': isDark }">
                        <div v-for="s in stats" :key="s.key" class="pz-tile flex items-center justify-between gap-2" :class="'pz-tile--' + s.tone">
                            <div class="min-w-0">
                                <p class="text-[10.5px] font-extrabold uppercase tracking-wider" :class="mutedClass">{{ s.label }}</p>
                                <p class="mt-0.5 text-3xl font-extrabold leading-tight">{{ s.value }}</p>
                                <p class="text-xs" :class="mutedClass">{{ s.note }}</p>
                            </div>

                            <!-- subjects: checklist -->
                            <svg v-if="s.key === 'subjects'" class="h-14 w-14 shrink-0" viewBox="0 0 64 64" aria-hidden="true">
                                <rect x="10" y="9" width="44" height="50" rx="8" fill="#fff" stroke="#60a5fa" stroke-width="3" />
                                <rect x="22" y="4" width="20" height="11" rx="4" fill="#3b82f6" />
                                <g fill="none" stroke="#2563eb" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round">
                                    <path d="m17 27 3.2 3.2L26 24M17 38l3.2 3.2L26 35M17 49l3.2 3.2L26 46" />
                                </g>
                                <g stroke="#93c5fd" stroke-width="3.2" stroke-linecap="round"><path d="M32 27h14M32 38h14M32 49h14" /></g>
                            </svg>
                            <!-- hours: alarm clock -->
                            <svg v-else-if="s.key === 'hours'" class="h-14 w-14 shrink-0" viewBox="0 0 64 64" aria-hidden="true">
                                <defs><linearGradient id="pzPur" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#a78bfa" /><stop offset="1" stop-color="#7c3aed" /></linearGradient></defs>
                                <circle cx="14" cy="14" r="8" fill="#7c3aed" /><circle cx="50" cy="14" r="8" fill="#7c3aed" />
                                <circle cx="32" cy="35" r="23" fill="url(#pzPur)" />
                                <circle cx="32" cy="35" r="17" fill="#fff" />
                                <path d="M32 24v11l7 4.5" fill="none" stroke="#6d28d9" stroke-width="3.4" stroke-linecap="round" stroke-linejoin="round" />
                                <path d="M20 58l5-6M44 58l-5-6" stroke="#6d28d9" stroke-width="3.4" stroke-linecap="round" />
                            </svg>
                            <!-- classes today: calendar with check -->
                            <svg v-else class="h-14 w-14 shrink-0" viewBox="0 0 64 64" aria-hidden="true">
                                <defs><linearGradient id="pzGrn" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#4ade80" /><stop offset="1" stop-color="#16a34a" /></linearGradient></defs>
                                <rect x="6" y="10" width="52" height="48" rx="10" fill="#fff" stroke="#86efac" stroke-width="3" />
                                <path d="M6 24v-4a10 10 0 0 1 10-10h32a10 10 0 0 1 10 10v4Z" fill="url(#pzGrn)" />
                                <rect x="17" y="4" width="5" height="12" rx="2.5" fill="#15803d" /><rect x="42" y="4" width="5" height="12" rx="2.5" fill="#15803d" />
                                <circle cx="32" cy="42" r="12" fill="url(#pzGrn)" />
                                <path d="m26 42 4.5 4.5L39 37.5" fill="none" stroke="#fff" stroke-width="3.6" stroke-linecap="round" stroke-linejoin="round" />
                            </svg>
                        </div>

                        <!-- teaching load -->
                        <div class="pz-tile pz-tile--peach flex items-center gap-3">
                            <div class="relative h-16 w-16 shrink-0">
                                <svg viewBox="0 0 80 80" class="h-full w-full -rotate-90" aria-hidden="true">
                                    <circle cx="40" cy="40" :r="RING_R" fill="none" stroke-width="10" :stroke="isDark ? 'rgba(255,255,255,0.12)' : '#fff'" />
                                    <circle cx="40" cy="40" :r="RING_R" fill="none" stroke-width="10" stroke-linecap="round" :stroke="loadBarColor" :stroke-dasharray="RING_C" :stroke-dashoffset="ringOffset" style="transition: stroke-dashoffset 0.6s ease" />
                                </svg>
                                <span class="absolute inset-0 flex items-center justify-center text-xs font-extrabold">{{ Math.round(workload.percent ?? 0) }}%</span>
                            </div>
                            <div class="min-w-0">
                                <p class="text-[10.5px] font-extrabold uppercase tracking-wider" :class="mutedClass">Teaching load</p>
                                <p class="text-xl font-extrabold leading-tight">
                                    {{ workload.current ?? 0 }}<span class="text-sm font-medium" :class="mutedClass"> / {{ workload.max ?? 0 }}</span>
                                </p>
                                <p class="text-xs" :class="mutedClass">{{ unitsLeft }} {{ workload.unit_label }} left</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- MY WEEK (calendar view) -->
                <section class="cal-card mb-5" :class="{ 'cal-card--dark': isDark }" :style="accentStyle">
                    <span class="cal-ring cal-ring--l" aria-hidden="true"></span>
                    <span class="cal-ring cal-ring--r" aria-hidden="true"></span>

                    <!-- header strip in the college color -->
                    <div class="cal-head">
                        <div class="flex items-center gap-3">
                            <div class="w-12 shrink-0 overflow-hidden rounded-xl bg-white text-center text-slate-900 shadow-md">
                                <div class="bg-red-500 py-0.5 text-[9px] font-extrabold uppercase tracking-wider text-white">{{ monthShort }}</div>
                                <div class="py-0.5 text-lg font-bold leading-tight">{{ now.getDate() }}</div>
                            </div>
                            <div>
                                <h2 class="text-base font-bold">My week</h2>
                                <p class="text-xs text-white/80">{{ monthLong }}<template v-if="timetable"> · {{ timetable.rangeText }}</template></p>
                            </div>
                        </div>
                        <span v-if="timetable" class="rounded-full bg-white/20 px-3 py-1 text-[11px] font-semibold text-white backdrop-blur">{{ timetable.rangeLabel }}</span>
                    </div>

                    <div class="cal-body">
                    <div v-if="!timetable" class="rounded-xl border border-dashed p-6 text-center text-sm" :class="isDark ? 'border-white/15 text-slate-400' : 'border-slate-200 text-slate-400'">
                        No classes scheduled yet.
                    </div>
                    <div v-else class="overflow-x-auto">
                        <div class="min-w-[600px] pb-3">
                            <!-- day headers: weekday + date number, today circled -->
                            <div class="grid" :style="{ gridTemplateColumns: `3.5rem repeat(${timetable.cols.length}, minmax(0, 1fr))` }">
                                <div></div>
                                <div v-for="c in timetable.cols" :key="'h-' + c.day" class="flex flex-col items-center gap-1 pb-2">
                                    <span class="text-[10.5px] font-bold uppercase tracking-wider" :class="c.isToday ? 'text-emerald-600' : mutedClass">{{ c.day }}</span>
                                    <span
                                        class="flex h-8 w-8 items-center justify-center rounded-full text-sm font-bold"
                                        :class="c.isToday ? 'bg-emerald-500 text-white shadow-md shadow-emerald-500/40' : ''"
                                    >{{ c.date }}</span>
                                </div>
                            </div>

                            <div class="relative grid pt-2" :style="{ gridTemplateColumns: `3.5rem repeat(${timetable.cols.length}, minmax(0, 1fr))` }">
                                <!-- time gutter -->
                                <div class="relative" :style="{ height: timetable.height + 'px' }">
                                    <span v-for="h in timetable.hours" :key="'g-' + h.t" class="absolute left-0 -translate-y-1/2 text-[10.5px] font-medium" :class="mutedClass" :style="{ top: h.top + 'px' }">{{ h.label }}</span>
                                </div>

                                <!-- day columns -->
                                <div
                                    v-for="c in timetable.cols"
                                    :key="'c-' + c.day"
                                    class="relative border-l last:border-r"
                                    :class="[
                                        isDark ? 'border-white/10' : 'border-slate-200',
                                        c.isToday ? (isDark ? 'bg-emerald-400/[0.07]' : 'bg-emerald-50/80') : (isDark ? 'bg-white/[0.03]' : 'bg-white/55'),
                                    ]"
                                    :style="{ height: timetable.height + 'px' }"
                                >
                                    <!-- current time -->
                                    <div v-if="c.isToday && timetable.nowTop !== null" class="pointer-events-none absolute left-0 right-0 z-20" :style="{ top: timetable.nowTop + 'px' }">
                                        <span class="absolute -left-1.5 -top-[5px] h-2.5 w-2.5 rounded-full bg-red-500"></span>
                                        <span class="block h-0.5 w-full bg-red-500"></span>
                                    </div>

                                    <div
                                        v-for="b in c.blocks"
                                        :key="b.key"
                                        class="absolute z-10 overflow-hidden rounded-lg px-2 py-1 text-[11px] leading-tight shadow-sm"
                                        :class="b.live ? 'ring-2 ring-emerald-500' : ''"
                                        :style="{
                                            top: b.top + 1 + 'px',
                                            height: b.height - 3 + 'px',
                                            left: `calc(${(b.lane / b.lanes) * 100}% + 3px)`,
                                            width: `calc(${100 / b.lanes}% - 6px)`,
                                            ...collegeSoftStyle(colorFor(b.collegeId), isDark),
                                            borderWidth: '1px 1px 1px 4px',
                                            ...(b.online ? { borderStyle: 'dashed solid dashed solid' } : { borderStyle: 'solid' }),
                                        }"
                                        :title="`${b.code} · ${b.section} · ${formatTime(b.start)}–${formatTime(b.end)}`"
                                    >
                                        <p class="truncate font-bold">{{ b.code }}</p>
                                        <p class="truncate opacity-85">{{ b.section }} · {{ b.online ? 'Online' : b.room }}</p>
                                        <p class="truncate font-semibold opacity-85">{{ formatTime(b.start).replace(':00', '') }} – {{ formatTime(b.end).replace(':00', '') }}</p>
                                    </div>
                                </div>

                                <!-- hour lines across the day columns (under the blocks) -->
                                <div
                                    v-for="h in timetable.hours"
                                    :key="'l-' + h.t"
                                    class="pointer-events-none absolute right-0 border-t"
                                    :class="isDark ? 'border-white/10' : 'border-slate-200'"
                                    :style="{ top: `calc(0.5rem + ${h.top}px)`, left: '3.5rem' }"
                                ></div>
                            </div>
                        </div>
                    </div>
                    </div>
                </section>

                <!-- Tentative notice -->
                <div
                    v-if="hasTentative"
                    class="mb-4 flex items-start gap-2 rounded-xl border px-4 py-3 text-sm"
                    :class="isDark ? 'border-amber-400/30 bg-amber-400/10 text-amber-200' : 'border-amber-200 bg-amber-50 text-amber-800'"
                >
                    <i class="pi pi-info-circle mt-0.5"></i>
                    <span>Subjects marked <strong>Tentative</strong> haven't been locked in yet and may still change.</span>
                </div>

                <!-- Subjects sit on a frosted-glass panel so they read cleanly over the photo -->
                <div class="subj-panel rounded-3xl p-4 sm:p-5">
                <!-- View toggle -->
                <div class="mb-3 flex items-center justify-between">
                    <h2 class="text-lg font-bold text-white">Assigned subjects</h2>
                    <div class="flex flex-wrap items-center justify-end gap-2">
                    <button
                        type="button"
                        class="inline-flex items-center gap-1.5 rounded-lg px-3 py-2 text-xs font-semibold transition-colors disabled:cursor-not-allowed disabled:opacity-50"
                        :class="'bg-white/15 text-white hover:bg-white/25'"
                        :disabled="!placements.length"
                        title="Print my schedule"
                        @click="printSchedule"
                    >
                        <i class="pi pi-print text-[12px]"></i>
                        Print
                    </button>
                    <div class="inline-flex rounded-lg bg-white/15 p-0.5">
                        <button
                            v-for="opt in [{ v: 'cards', l: 'Cards' }, { v: 'table', l: 'Table' }, { v: 'grid', l: 'Weekly grid' }]"
                            :key="opt.v"
                            type="button"
                            class="rounded-md px-3 py-1.5 text-xs font-semibold transition-colors"
                            :class="view === opt.v ? 'bg-emerald-500 text-white' : 'text-white/80 hover:text-white'"
                            @click="view = opt.v"
                        >
                            {{ opt.l }}
                        </button>
                    </div>
                    </div>
                </div>

                <div
                    v-if="!placements.length"
                    class="rounded-xl border border-dashed border-white/40 p-8 text-center text-sm text-white/85"
                >
                    No subjects have been assigned to you for this semester yet.
                </div>

                <!-- Cards -->
                <div v-else-if="view === 'cards'" class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
                    <article
                        v-for="p in placements"
                        :key="p.id"
                        class="fx-card relative overflow-hidden rounded-2xl border p-4 pl-5"
                        :class="cardClass"
                    >
                        <span class="absolute inset-y-0 left-0 w-1.5" :style="{ backgroundColor: colorFor(p.college_id) }"></span>
                        <div class="flex items-start justify-between gap-2">
                            <div class="min-w-0">
                                <p class="text-lg font-bold leading-tight">{{ p.subject_code }}</p>
                                <p class="truncate text-xs" :class="mutedClass">{{ p.subject_title }}</p>
                            </div>
                            <Tag :value="statusLabel(p.status)" :severity="statusSeverity(p.status)" />
                        </div>
                        <div class="mt-3 flex flex-wrap items-center gap-2 text-xs">
                            <span class="rounded-md px-2 py-0.5 font-semibold" :class="isDark ? 'bg-white/10' : 'bg-slate-100'">{{ p.section_code }}</span>
                            <span class="rounded-md px-2 py-0.5 font-semibold" :class="isDark ? 'bg-white/10' : 'bg-slate-100'">{{ p.load }} {{ workload.unit_label }}</span>
                        </div>
                        <ul class="mt-3 space-y-1.5 text-sm">
                            <li v-for="s in p.schedules" :key="s.id" class="flex items-start gap-2">
                                <i class="pi pi-clock mt-1 text-[11px]" :class="mutedClass"></i>
                                <span v-if="s.days">
                                    {{ s.days }} · {{ formatTime(s.start_time) }}–{{ formatTime(s.end_time) }}
                                    <span class="block text-xs" :class="mutedClass"><i :class="s.delivery_mode === 'online' ? 'pi pi-video' : 'pi pi-map-marker'" class="mr-1 text-[10px]"></i>{{ s.delivery_mode === 'online' ? 'Online' : (s.room_name || '—') }}</span>
                                    <span v-if="s.shared_with_section" class="mt-0.5 inline-block rounded bg-amber-50 px-1.5 py-0.5 text-[10px] font-medium text-amber-700">Shared with {{ s.shared_with_section }}</span>
                                </span>
                                <span v-else :class="mutedClass">Not yet scheduled</span>
                            </li>
                        </ul>
                    </article>
                </div>

                <!-- Table -->
                <DataTable
                    v-else-if="view === 'table'"
                    :value="placements"
                    dataKey="id"
                    stripedRows
                    responsiveLayout="scroll"
                    class="overflow-hidden rounded-xl"
                    :class="isDark ? 'sched-table-dark' : 'neu-inset neu-table'"
                >
                    <Column field="subject_code" header="Subject" style="min-width: 12rem">
                        <template #body="{ data }">
                            <div class="font-medium">{{ data.subject_code }}</div>
                            <div class="text-xs" :class="mutedClass">{{ data.subject_title }}</div>
                        </template>
                    </Column>
                    <Column field="section_code" header="Section" style="min-width: 8rem" />
                    <Column header="Schedule" style="min-width: 14rem">
                        <template #body="{ data }">
                            <div class="flex flex-col gap-1.5">
                                <div v-for="schedule in data.schedules" :key="schedule.id">
                                    <span v-if="schedule.days">
                                        {{ schedule.days }} &middot; {{ formatTime(schedule.start_time) }}–{{ formatTime(schedule.end_time) }}
                                        <span
                                            v-if="schedule.shared_with_section"
                                            class="ml-1 inline-block rounded bg-amber-50 px-1.5 py-0.5 text-[10px] font-medium text-amber-700"
                                        >
                                            Shared with {{ schedule.shared_with_section }}
                                        </span>
                                    </span>
                                    <span v-else :class="mutedClass">Not yet scheduled</span>
                                </div>
                            </div>
                        </template>
                    </Column>
                    <Column header="Room" style="min-width: 8rem">
                        <template #body="{ data }">
                            <div class="flex flex-col gap-1.5">
                                <div v-for="schedule in data.schedules" :key="schedule.id">{{ schedule.room_name || '—' }}</div>
                            </div>
                        </template>
                    </Column>
                    <Column header="Load" style="width: 7rem">
                        <template #body="{ data }">{{ data.load }} {{ workload.unit_label }}</template>
                    </Column>
                    <Column header="Status" style="width: 8rem">
                        <template #body="{ data }">
                            <Tag :value="statusLabel(data.status)" :severity="statusSeverity(data.status)" />
                        </template>
                    </Column>
                </DataTable>

                <div v-else class="rounded-2xl p-2" :class="isDark ? 'bg-[#0B1220]/60' : 'bg-white'">
                    <FacultyWeekGrid :placements="placements" :scheduling-window="schedulingWindow" :is-dark="isDark" />
                </div>
                </div>
            </template>

            <!-- Footer (same wording as the Welcome page), on a frosted pill so it reads over the photo -->
            <div class="mt-8 flex justify-center">
                <p
                    class="rounded-full border px-4 py-1.5 text-center text-xs backdrop-blur-md"
                    :class="isDark ? 'border-white/10 bg-[#0B1220]/55 text-white/70' : 'border-white/80 bg-white/70 text-slate-600'"
                >
                    <template v-if="schoolBranding.name">&copy; 2026 {{ schoolBranding.name }} — by CLASSLY @ DJS</template>
                    <template v-else>CLASSLY &copy; 2026 - DJS</template>
                </p>
            </div>
        </div>
    </AppLayout>
</template>

<style scoped>
/* Dark-mode table for My Schedule. (app.css's .neu-table-dark uses :deep(),
   which only works inside a scoped block, so it never applied — the table
   stayed white. These rules live here so they actually take effect.) */
.sched-table-dark {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.1);
}
.sched-table-dark :deep(.p-datatable-table-container),
.sched-table-dark :deep(.p-datatable-table),
.sched-table-dark :deep(.p-datatable-tbody > tr),
.sched-table-dark :deep(.p-datatable-tbody > tr > td) {
    background: transparent !important;
    color: #e2e8f0 !important;
}
.sched-table-dark :deep(.p-datatable-thead > tr > th) {
    background: rgba(255, 255, 255, 0.07) !important;
    color: #cbd5e1 !important;
    border-color: rgba(255, 255, 255, 0.1) !important;
}
.sched-table-dark :deep(.p-datatable-tbody > tr > td) {
    border-color: rgba(255, 255, 255, 0.08) !important;
}
.sched-table-dark :deep(.p-datatable-tbody > tr:nth-child(even)) {
    background: rgba(255, 255, 255, 0.045) !important;
}
.sched-table-dark :deep(.p-datatable-tbody > tr:hover) {
    background: rgba(255, 255, 255, 0.09) !important;
}

/* ===== Nametag header =====
   Colored by the faculty's College Color (--nt-* vars set from
   collegeAccentVars in the script). Light card, deep-shade badge with the
   profile photo, a brighter swoosh behind it, greeting + details on the right.
   Fallback values keep the original blue if the vars are ever missing. */
.nt {
    --nt-base: #2563eb;
    --nt-light: #60a5fa;
    --nt-deep: #0b3bb5;
    --nt-deeper: #0a2a8c;
    --nt-ink: #0b1f66;
    --nt-tint: rgba(37, 99, 235, 0.2);
    --nt-wash: rgba(37, 99, 235, 0.14);
    --nt-on: #fff;
    position: relative;
    display: flex;
    align-items: stretch;
    margin-bottom: 1.25rem;
    overflow: hidden;
    border-radius: 1.6rem;
    border: 1.5px solid var(--nt-base);
    /* frosted glass: see-through, with the page backdrop blurred behind it */
    background: linear-gradient(100deg, rgba(255, 255, 255, 0.82) 0%, rgba(255, 255, 255, 0.6) 55%, rgba(255, 255, 255, 0.3) 100%);
    -webkit-backdrop-filter: blur(16px) saturate(1.2);
    backdrop-filter: blur(16px) saturate(1.2);
    box-shadow: 0 16px 34px -16px var(--nt-base);
    color: var(--nt-ink);
}
.nt--dark {
    border-color: var(--nt-base);
    background: linear-gradient(100deg, rgba(11, 18, 32, 0.78) 0%, rgba(11, 18, 32, 0.55) 60%, rgba(11, 18, 32, 0.35) 100%);
    box-shadow: 0 16px 34px -16px rgba(0, 0, 0, 0.6);
    color: #fff;
}

/* the building: sharp and full-strength, fading out toward the text */
.nt-campus {
    position: absolute;
    inset: 0 0 0 45%;
    background: url('/bg.png') right center / cover no-repeat;
    opacity: 1;
    filter: saturate(1.12) contrast(1.06);
    /* short fade only at the left edge — the rest of the photo is fully visible */
    -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 28%);
    mask-image: linear-gradient(to right, transparent 0%, #000 28%);
    pointer-events: none;
}
/* dark mode: the same night photo the page backdrop uses */
.nt--dark .nt-campus {
    background-image: url('/bg-dark.png');
}
/* corner accent, top-right */
.nt-corner {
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

/* badge + the brighter swoosh behind it */
.nt-swoosh,
.nt-badge {
    border-radius: 0 42% 42% 0 / 0 50% 50% 0;
}
.nt-swoosh {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    width: 10.2rem;
    background: linear-gradient(160deg, var(--nt-light), var(--nt-base));
}
.nt-badge {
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
.nt-badge-inner {
    display: flex;
    flex-direction: column;
    align-items: center;
}
.nt-photo {
    position: relative;
    display: block;
    width: 6.4rem;
    height: 6.4rem;
    overflow: hidden;
    border-radius: 9999px;
    border: 4px solid #fff;
    background: rgba(255, 255, 255, 0.15);
    box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.28), 0 8px 20px -8px rgba(0, 0, 0, 0.5);
    transition: box-shadow 0.2s ease;
}
.nt-photo:hover,
.nt-photo:focus-visible {
    outline: none;
    box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.85), 0 8px 20px -8px rgba(0, 0, 0, 0.5);
}
.nt-photo-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.nt-photo-initial {
    display: flex;
    width: 100%;
    height: 100%;
    align-items: center;
    justify-content: center;
    font-size: 2.4rem;
    font-weight: 700;
    color: #fff;
}
.nt-photo-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.2rem;
    background: rgba(0, 0, 0, 0.55);
    color: #fff;
    font-size: 0.66rem;
    font-weight: 600;
    opacity: 0;
    transition: opacity 0.2s ease;
}
.nt-photo:hover .nt-photo-overlay,
.nt-photo:focus-visible .nt-photo-overlay,
.nt-photo-overlay--on {
    opacity: 1;
}
.nt-remove {
    margin-top: 0.4rem;
    font-size: 0.64rem;
    color: rgba(255, 255, 255, 0.78);
    text-underline-offset: 2px;
}
.nt-remove:hover {
    color: #fff;
    text-decoration: underline;
}

/* right-hand details */
.nt-body {
    position: relative;
    z-index: 1;
    min-width: 0;
    flex: 1;
    padding: 1.1rem 4rem 1.1rem 1.5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
.nt-date {
    display: flex;
    align-items: center;
    gap: 0.55rem;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #52607a;
}
.nt--dark .nt-date {
    color: #cbd5e1;
}
.nt-date-icon {
    width: 1.3rem;
    height: 1.3rem;
    flex: none;
    color: var(--nt-base);
}
.nt-date-line {
    height: 1px;
    flex: 1;
    max-width: 18rem;
    background: linear-gradient(to right, rgba(82, 96, 122, 0.35), transparent);
}
.nt-greeting {
    margin-top: 0.25rem;
    font-size: clamp(1.25rem, 2.8vw, 1.85rem);
    font-weight: 800;
    line-height: 1.15;
    letter-spacing: -0.02em;
    color: var(--nt-ink);
}
.nt--dark .nt-greeting {
    color: #fff;
}
.nt-name {
    display: flex;
    align-items: center;
    margin-top: 0.3rem;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #5f6d86;
}
.nt--dark .nt-name {
    color: #cbd5e1;
}
.nt-name::after {
    content: '';
    width: 1px;
    height: 1.1rem;
    margin-left: 0.8rem;
    background: rgba(82, 96, 122, 0.45);
}
.nt-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-top: 0.7rem;
}
.nt-pill {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.32rem 0.8rem;
    border-radius: 9999px;
    font-size: 0.74rem;
    font-weight: 600;
    line-height: 1.2;
}
.nt-pill svg {
    width: 0.95rem;
    height: 0.95rem;
    flex: none;
}
.nt-pill--soft {
    background: var(--nt-tint);
    color: var(--nt-ink);
}
.nt-pill--solid {
    background: var(--nt-base);
    color: var(--nt-on);
    box-shadow: 0 5px 12px -6px var(--nt-base);
}
.nt--dark .nt-pill--soft {
    background: rgba(255, 255, 255, 0.12);
    color: #e2e8f0;
}
.nt-error {
    margin-top: 0.4rem;
    font-size: 0.7rem;
    font-weight: 500;
    color: #b45309;
}
.nt--dark .nt-error {
    color: #fde68a;
}

/* phones: badge goes on top, details below */
@media (max-width: 640px) {
    .nt {
        flex-direction: column;
        border-radius: 1.3rem;
    }
    .nt-swoosh,
    .nt-badge {
        border-radius: 0 0 50% 50% / 0 0 1.4rem 1.4rem;
    }
    .nt-swoosh {
        display: none;
    }
    .nt-badge {
        width: 100%;
        padding: 1rem 1rem 1.5rem;
        border-bottom: 6px solid var(--nt-light);
    }
    .nt-body {
        padding: 1rem 1.1rem 1.25rem;
        align-items: center;
        text-align: center;
    }
    .nt-date-line,
    .nt-name::after,
    .nt-corner {
        display: none;
    }
    .nt-pills {
        justify-content: center;
    }
}

@media (prefers-reduced-motion: reduce) {
    .nt-photo,
    .nt-photo-overlay {
        transition: none;
    }
}

/* ===== Assigned subjects panel — same look as the Dashboard "Quick Actions"
   card: blue gradient, faint dot pattern, red accent line along the bottom. */
.subj-panel {
    position: relative;
    overflow: hidden;
    border-bottom: 4px solid #ef3340;
    background:
        radial-gradient(rgba(255, 255, 255, 0.18) 1px, transparent 1.3px) 0 0 / 12px 12px,
        linear-gradient(135deg, #1b2cc1 0%, #2563eb 55%, #0ea5e9 100%);
    box-shadow: 0 10px 24px -10px rgba(2, 30, 84, 0.5);
}

/* ===== My week — desk-calendar card =====
   Solid sheet, header strip in the College Color (--nt-* vars from
   accentStyle), and binder rings along the top edge. */
.cal-card {
    position: relative;
    border-radius: 1.5rem;
    background: #ffffff;
    border: 1px solid rgba(15, 23, 42, 0.08);
    box-shadow: 0 18px 36px -20px var(--nt-base, #2563eb), 0 2px 6px rgba(15, 23, 42, 0.06);
    color: #0f172a;
}
.cal-card--dark {
    background: rgba(11, 18, 32, 0.94);
    border-color: rgba(255, 255, 255, 0.1);
    color: #fff;
}
.cal-head {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding: 1.1rem 1.25rem 1rem;
    border-radius: 1.5rem 1.5rem 0 0;
    color: #fff;
    background:
        radial-gradient(rgba(255, 255, 255, 0.16) 1px, transparent 1.3px) 0 0 / 12px 12px,
        linear-gradient(135deg, var(--nt-deeper, #0a2a8c) 0%, var(--nt-deep, #0b3bb5) 55%, var(--nt-base, #2563eb) 100%);
}
.cal-body {
    padding: 1.1rem 1.25rem 1.25rem;
}
.cal-ring {
    position: absolute;
    top: -8px;
    z-index: 5;
    width: 12px;
    height: 28px;
    border-radius: 9999px;
    background: linear-gradient(90deg, #f8fafc, #cbd5e1 55%, #94a3b8);
    border: 2px solid rgba(15, 23, 42, 0.55);
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.35);
}
.cal-ring--l {
    left: 12%;
}
.cal-ring--r {
    right: 12%;
}

/* ===== Today + stats — playful pastel style ===== */
.pz-today {
    padding: 1.1rem 1.25rem 1.25rem;
    border-radius: 1.75rem;
    background: linear-gradient(135deg, #ffffff 0%, #eef7ff 100%);
    border: 1.5px solid rgba(147, 197, 253, 0.65);
    box-shadow: 0 16px 32px -18px rgba(59, 130, 246, 0.55), inset 0 1px 0 #fff;
    color: #0f172a;
}
.pz-spark {
    fill: #fbbf24;
}
.pz-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.35rem 0.8rem;
    border-radius: 9999px;
    font-size: 0.72rem;
    font-weight: 600;
    color: #2563eb;
    background: #e0f0ff;
    border: 1px solid #bfdbfe;
}
.pz-live {
    background: linear-gradient(100deg, #dcfce7 0%, #f0fdf4 100%);
    border: 1px solid #bbf7d0;
    border-left: 6px solid #4ade80;
}
.pz-divider {
    border-right: 1px solid rgba(34, 197, 94, 0.25);
}
.pz-row {
    background: rgba(255, 255, 255, 0.8);
    border: 1px solid #e2e8f0;
    border-left: 6px solid #cbd5e1;
}
.pz-empty {
    background: rgba(255, 255, 255, 0.7);
    border: 1.5px dashed #bfdbfe;
}
.pz-next {
    background: linear-gradient(100deg, #fff1cf 0%, #fff7e6 100%);
    border: 1px solid #fde4a8;
    color: #422006;
}

.pz-tile {
    padding: 0.9rem 1rem;
    border-radius: 1.5rem;
    border: 1.5px solid transparent;
    box-shadow: 0 12px 26px -16px rgba(15, 23, 42, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.8);
    color: #0f172a;
}
.pz-tile--blue {
    background: linear-gradient(145deg, #e3f3ff, #c3e4ff);
    border-color: #a8d6fb;
}
.pz-tile--purple {
    background: linear-gradient(145deg, #f0ecff, #ddd2ff);
    border-color: #cbbdf8;
}
.pz-tile--green {
    background: linear-gradient(145deg, #e1fbe9, #c0f0d2);
    border-color: #a5e4bd;
}
.pz-tile--peach {
    background: linear-gradient(145deg, #fff6df, #ffe4b5);
    border-color: #fbd48c;
}

/* dark mode: same colors, deep and translucent */
.pz--dark.pz-today,
.pz--dark .pz-today {
    background: linear-gradient(135deg, rgba(11, 18, 32, 0.94), rgba(14, 28, 66, 0.9));
    border-color: rgba(96, 165, 250, 0.35);
    color: #fff;
}
.pz--dark .pz-chip {
    color: #bfdbfe;
    background: rgba(96, 165, 250, 0.15);
    border-color: rgba(96, 165, 250, 0.3);
}
.pz--dark .pz-live {
    background: linear-gradient(100deg, rgba(34, 197, 94, 0.2), rgba(34, 197, 94, 0.06));
    border-color: rgba(74, 222, 128, 0.3);
    border-left-color: #4ade80;
}
.pz--dark.pz-today .pz-row,
.pz--dark .pz-row {
    background: rgba(255, 255, 255, 0.05);
    border-color: rgba(255, 255, 255, 0.1);
}
.pz--dark .pz-empty {
    background: rgba(255, 255, 255, 0.04);
    border-color: rgba(255, 255, 255, 0.15);
}
.pz--dark .pz-next {
    background: linear-gradient(100deg, rgba(251, 191, 36, 0.2), rgba(251, 191, 36, 0.07));
    border-color: rgba(251, 191, 36, 0.3);
    color: #fff;
}
.pz--dark .pz-tile {
    color: #fff;
    box-shadow: 0 12px 26px -16px rgba(0, 0, 0, 0.6);
}
.pz--dark .pz-tile--blue {
    background: linear-gradient(145deg, rgba(56, 189, 248, 0.22), rgba(11, 18, 32, 0.9));
    border-color: rgba(56, 189, 248, 0.35);
}
.pz--dark .pz-tile--purple {
    background: linear-gradient(145deg, rgba(167, 139, 250, 0.24), rgba(11, 18, 32, 0.9));
    border-color: rgba(167, 139, 250, 0.35);
}
.pz--dark .pz-tile--green {
    background: linear-gradient(145deg, rgba(52, 211, 153, 0.22), rgba(11, 18, 32, 0.9));
    border-color: rgba(52, 211, 153, 0.35);
}
.pz--dark .pz-tile--peach {
    background: linear-gradient(145deg, rgba(251, 191, 36, 0.22), rgba(11, 18, 32, 0.9));
    border-color: rgba(251, 191, 36, 0.35);
}

/* ===== Card effects =====
   .fx-card : a light that travels around the card's border + hover lift,
              glow and a spotlight that follows the cursor.
   .fx-lift : hover lift + cursor spotlight only (small inner tiles). */
@property --fx-angle {
    syntax: '<angle>';
    inherits: false;
    initial-value: 0deg;
}
@keyframes fx-spin {
    to {
        --fx-angle: 360deg;
    }
}
.fx-card,
.fx-lift {
    position: relative;
    --mx: 50%;
    --my: 50%;
    transition: transform 0.25s ease, box-shadow 0.25s ease;
}
.fx-card:hover,
.fx-lift:hover {
    transform: translateY(-3px);
}
.fx-card.fx-calm:hover {
    transform: none;
}
.fx-card:hover {
    box-shadow: 0 14px 34px -10px rgba(56, 189, 248, 0.55), 0 0 0 1px rgba(125, 211, 252, 0.35);
}
.fx-lift:hover {
    box-shadow: 0 8px 20px -8px rgba(56, 189, 248, 0.5);
}

/* travelling border light */
.fx-card::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    padding: 2px;
    background: conic-gradient(from var(--fx-angle), transparent 0 62%, rgba(56, 189, 248, 0.95) 80%, rgba(167, 139, 250, 0.95) 90%, #fff 96%, transparent 100%);
    -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
    -webkit-mask-composite: xor;
    mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);
    animation: fx-spin 5s linear infinite;
    pointer-events: none;
    opacity: 0.85;
    transition: opacity 0.25s ease;
}
.fx-card:hover::before {
    opacity: 1;
}

/* cursor spotlight */
.fx-card::after,
.fx-lift::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: radial-gradient(240px circle at var(--mx) var(--my), rgba(125, 211, 252, 0.2), transparent 65%);
    opacity: 0;
    transition: opacity 0.25s ease;
    pointer-events: none;
}
.fx-card:hover::after,
.fx-lift:hover::after {
    opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
    .fx-card::before {
        animation: none;
    }
    .fx-card:hover,
    .fx-lift:hover {
        transform: none;
    }
}
</style>