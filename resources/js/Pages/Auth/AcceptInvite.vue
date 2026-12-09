<script setup>
import { computed } from 'vue';
import { Head, Link, useForm, usePage } from '@inertiajs/vue3';
import InputText from 'primevue/inputtext';
import Password from 'primevue/password';
import Button from 'primevue/button';
import Message from 'primevue/message';
import ThemeToggle from '@/Components/ThemeToggle.vue';
import IdCardShell from '@/Components/IdCardShell.vue';
import { useTheme } from '@/composables/useTheme';

/**
 * ACCEPT INVITE — where a faculty member lands from the emailed (or
 * hand-delivered) "set your password" link. Posts to the invitation
 * endpoint (FacultyInviteController), which enforces the Settings >
 * Security password policy and marks the account as set up.
 *
 * Visual twin of the Login page: same campus photo, blurred schedule
 * preview, dots/rings and waves, with the card drawn as the same ID
 * (IdCardShell + lanyard) the Login uses.
 */
const props = defineProps({
    email: { type: String, default: '' },
    token: { type: String, required: true },
    // False when the link is expired, already used, or the account can't use it.
    valid: { type: Boolean, default: false },
    policyDescription: { type: String, default: '' },
});

const { theme } = useTheme();
const isDark = computed(() => theme.value === 'dark');

const form = useForm({
    token: props.token,
    email: props.email,
    password: '',
    password_confirmation: '',
});

const submit = () => {
    form.post(route('invite.store'), {
        onFinish: () => form.reset('password', 'password_confirmation'),
    });
};

const inputClass = computed(() =>
    isDark.value
        ? '!text-white placeholder:!text-slate-500'
        : '!text-[#1E293B] placeholder:!text-slate-400'
);

// Static lanyard print (decorative), same as the Login card.
const laceText = 'CLASSLY • '.repeat(8);

// Flat, ID-style field box (same as the Login card).
const fieldClass = computed(() =>
    isDark.value
        ? '!rounded-lg !border !border-white/15 !bg-white/5'
        : '!rounded-lg !border !border-slate-300 !bg-slate-50'
);

// School branding footer (Settings → General), same as the Login card.
const page = usePage();
const schoolBranding = computed(() => page.props.schoolBranding ?? { name: null, logoUrl: null });

// Decorative, blurred schedule preview on the left (purely visual).
const ghostDays = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'];
const ghostSlots = ['7:00 - 8:00', '8:00 - 9:00', '9:00 - 10:00', '10:00 - 11:00'];
const ghostChips = [
    { d: 0, s: 0, code: 'ENG 101', c: 'bg-sky-200 text-sky-700' },
    { d: 1, s: 1, code: 'MATH 101', c: 'bg-emerald-200 text-emerald-700' },
    { d: 2, s: 2, code: 'SCI 101', c: 'bg-rose-200 text-rose-600' },
    { d: 3, s: 3, code: 'FIL 101', c: 'bg-amber-200 text-amber-700' },
];
const ghostChipAt = (d, s) => ghostChips.find((x) => x.d === d && x.s === s);
</script>

<template>
    <Head title="Set your password" />

    <!-- Fixed to the viewport height: the page itself never scrolls -->
    <div
        class="relative h-screen w-full overflow-hidden bg-gradient-to-br"
        style="height: 100dvh;"
        :class="isDark ? 'from-[#0C2340] via-[#0B1B33] to-[#0B1220]' : 'from-[#E3F2FE] via-[#BDE0FC] to-[#7DD3FC]'"
    >
        <!-- Campus photo, faded on the right -->
        <div class="pointer-events-none absolute inset-0">
            <img :src="isDark ? '/bg-dark.png' : '/bg.png'" alt="" aria-hidden="true" class="h-full w-full object-cover object-right blur-[2px]" :class="isDark ? 'opacity-20' : 'opacity-35'" />
            <div
                class="absolute inset-0 bg-gradient-to-r"
                :class="isDark ? 'from-[#0B1220]/80 via-[#0B1220]/40 to-transparent' : 'from-[#E3F2FE]/80 via-[#BDE0FC]/30 to-transparent'"
            ></div>
        </div>

        <!-- Blurred schedule preview (left) -->
        <div
            class="pointer-events-none absolute -left-10 top-[34%] hidden w-[34rem] -rotate-6 rounded-2xl p-5 blur-[2px] lg:block"
            :class="isDark ? 'bg-white/5 opacity-50' : 'bg-white/50 opacity-70'"
            aria-hidden="true"
        >
            <p class="mb-3 text-sm font-bold" :class="isDark ? 'text-sky-200' : 'text-[#0A6CF0]'">Class Schedule</p>
            <div class="grid text-[9px]" style="grid-template-columns: 4rem repeat(5, minmax(0, 1fr));">
                <div></div>
                <div v-for="day in ghostDays" :key="day" class="pb-2 text-center font-semibold" :class="isDark ? 'text-slate-300' : 'text-slate-500'">{{ day }}</div>
                <template v-for="(slot, si) in ghostSlots" :key="slot">
                    <div class="flex h-10 items-center border-t pr-1" :class="isDark ? 'border-white/10 text-slate-400' : 'border-slate-200 text-slate-500'">{{ slot }}</div>
                    <div v-for="(day, di) in ghostDays" :key="slot + day" class="h-10 border-l border-t p-0.5" :class="isDark ? 'border-white/10' : 'border-slate-200'">
                        <div v-if="ghostChipAt(di, si)" class="flex h-full items-center rounded-md px-1.5 font-bold" :class="ghostChipAt(di, si).c">{{ ghostChipAt(di, si).code }}</div>
                    </div>
                </template>
            </div>
        </div>

        <!-- Decorative dots, rings and bubbles -->
        <div class="pointer-events-none absolute inset-0 overflow-hidden">
            <div class="absolute -left-8 top-32 h-24 w-24 rounded-full border-2" :class="isDark ? 'border-white/20' : 'border-white/90'"></div>
            <div class="absolute left-[3%] top-16 h-10 w-10 rounded-full" :class="isDark ? 'bg-white/10' : 'bg-white/70'"></div>
            <div class="absolute right-[14%] top-24 h-8 w-8 rounded-full" :class="isDark ? 'bg-white/10' : 'bg-white/60'"></div>
            <div class="absolute -right-8 top-40 h-24 w-24 rounded-full" :class="isDark ? 'bg-white/10' : 'bg-white/50'"></div>
            <div class="absolute -right-6 top-[55%] h-20 w-20 rounded-full border-2" :class="isDark ? 'border-white/15' : 'border-white/80'"></div>
            <div class="absolute bottom-10 left-[2%] h-32 w-32 rounded-full border-2" :class="isDark ? 'border-white/15' : 'border-white/80'"></div>
            <div class="absolute bottom-6 right-[2%] h-24 w-24 rounded-full border-2" :class="isDark ? 'border-white/15' : 'border-white/80'"></div>
            <svg class="absolute left-[7%] top-[22%] hidden h-16 w-16 opacity-70 lg:block" :class="isDark ? 'text-white/60' : 'text-white'" viewBox="0 0 60 60" fill="currentColor">
                <circle v-for="n in 16" :key="'l-' + n" :cx="(n % 4) * 16 + 4" :cy="Math.floor(n / 4) * 16 + 4" r="2" />
            </svg>
            <svg class="absolute right-[8%] top-[14%] hidden h-16 w-16 opacity-70 lg:block" :class="isDark ? 'text-white/60' : 'text-white'" viewBox="0 0 60 60" fill="currentColor">
                <circle v-for="n in 16" :key="'r-' + n" :cx="(n % 4) * 16 + 4" :cy="Math.floor(n / 4) * 16 + 4" r="2" />
            </svg>
            <svg class="absolute bottom-[22%] right-[6%] hidden h-16 w-16 opacity-70 lg:block" :class="isDark ? 'text-white/60' : 'text-white'" viewBox="0 0 60 60" fill="currentColor">
                <circle v-for="n in 16" :key="'b-' + n" :cx="(n % 4) * 16 + 4" :cy="Math.floor(n / 4) * 16 + 4" r="2" />
            </svg>
        </div>

        <!-- Waves along the bottom -->
        <svg class="pointer-events-none absolute bottom-0 left-0 block w-full" viewBox="0 0 1440 220" preserveAspectRatio="none" style="height: 22vh; min-height: 120px;">
            <path :fill="isDark ? 'rgba(2,132,199,0.18)' : 'rgba(255,255,255,0.55)'" d="M0,110 C200,40 420,60 640,110 C860,160 1100,150 1440,60 L1440,220 L0,220 Z" />
            <path :fill="isDark ? 'rgba(2,132,199,0.3)' : 'rgba(56,189,248,0.45)'" d="M0,150 C240,90 460,110 700,150 C940,190 1200,170 1440,100 L1440,220 L0,220 Z" />
            <path :fill="isDark ? 'rgba(2,132,199,0.45)' : 'rgba(14,165,233,0.55)'" d="M0,185 C260,150 520,165 760,190 C1000,215 1220,200 1440,160 L1440,220 L0,220 Z" />
        </svg>

        <!-- Top bar: brand (left) + theme toggle (right) -->
        <div class="absolute inset-x-0 top-0 z-20 flex items-center justify-between px-6 pt-6 lg:px-10">
            <Link :href="route('welcome')" class="flex items-center gap-2.5">
                <img src="/logo.png" alt="CLASSLY" class="h-10 w-10 rounded-xl bg-white object-contain p-1 shadow-md" />
                <span class="text-xl font-extrabold tracking-tight" style="font-family: 'Baloo 2', 'Inter', sans-serif;">
                    <span style="color: #1B2CC1;">CLASS</span><span class="text-red-500">LY</span>
                </span>
            </Link>
            <ThemeToggle />
        </div>

        <!-- ID card, centered in the viewport. Only scrolls internally on short screens -->
        <div class="relative z-10 flex h-full w-full overflow-y-auto overflow-x-hidden px-6 pb-4 pt-16">
            <div class="m-auto w-full max-w-[24rem]">
                <div class="id-swing">
                    <!-- Lanyard -->
                    <div class="id-lace" aria-hidden="true">
                        <span class="id-lace__text">{{ laceText }}</span>
                    </div>
                    <span class="id-clip" aria-hidden="true"></span>

                    <IdCardShell :is-dark="isDark" :badge="valid ? 'Account Activation' : 'Link Expired'">
                        <!-- Link expired / already used -->
                        <template v-if="!valid">
                            <h2 class="text-lg font-bold leading-tight" :class="isDark ? 'text-white' : 'text-[#1E293B]'">This link can't be used</h2>
                            <p class="mt-1 text-xs leading-relaxed" :class="isDark ? 'text-slate-300' : 'text-slate-500'">
                                The invitation link has expired or was already used. If you already set your password, log in
                                (use <strong>Forgot password?</strong> if you've forgotten it). Otherwise, ask the
                                Registrar's office to send you a new invitation.
                            </p>
                            <Link :href="route('login')" class="mt-4 block">
                                <Button
                                    type="button"
                                    label="Go to login"
                                    class="!w-full !rounded-lg !border-[#2563EB] !bg-[#2563EB] !font-bold !tracking-wide"
                                    size="large"
                                />
                            </Link>
                        </template>

                        <!-- Set password -->
                        <template v-else>
                            <h2 class="text-lg font-bold leading-tight" :class="isDark ? 'text-white' : 'text-[#1E293B]'">Set your password</h2>
                            <p class="mt-0.5 text-xs" :class="isDark ? 'text-slate-300' : 'text-slate-500'">
                                Welcome! Choose a password to activate your CLASSLY account.
                            </p>

                            <form class="invite-form mt-4 flex flex-col gap-3" @submit.prevent="submit">
                                <Message
                                    v-if="form.errors.email"
                                    severity="error"
                                    :closable="false"
                                    :class="isDark ? '!border-red-400/30 !bg-red-400/10 !text-red-200' : '!border-red-300 !bg-red-50 !text-red-700'"
                                >
                                    {{ form.errors.email }}
                                </Message>

                                <div class="flex flex-col gap-1.5">
                                    <label for="email" class="id-label" :class="{ 'id-label--dark': isDark }">Email</label>
                                    <InputText
                                        id="email"
                                        v-model="form.email"
                                        type="email"
                                        readonly
                                        autocomplete="username"
                                        :class="['w-full', fieldClass, inputClass, 'invite-readonly']"
                                    />
                                </div>

                                <div class="flex flex-col gap-1.5">
                                    <label for="password" class="id-label" :class="{ 'id-label--dark': isDark }">New Password</label>
                                    <Password
                                        id="password"
                                        v-model="form.password"
                                        toggleMask
                                        :feedback="false"
                                        autocomplete="new-password"
                                        :inputClass="['w-full', fieldClass, inputClass]"
                                        class="w-full"
                                        :invalid="!!form.errors.password"
                                        placeholder="••••••••"
                                        autofocus
                                    />
                                    <small v-if="policyDescription" class="text-[11px] leading-snug" :class="isDark ? 'text-slate-400' : 'text-slate-500'">{{ policyDescription }}</small>
                                    <small v-if="form.errors.password" class="text-red-400">
                                        {{ form.errors.password }}
                                    </small>
                                </div>

                                <div class="flex flex-col gap-1.5">
                                    <label for="password_confirmation" class="id-label" :class="{ 'id-label--dark': isDark }">Confirm New Password</label>
                                    <Password
                                        id="password_confirmation"
                                        v-model="form.password_confirmation"
                                        :feedback="false"
                                        toggleMask
                                        autocomplete="new-password"
                                        :inputClass="['w-full', fieldClass, inputClass]"
                                        class="w-full"
                                        :invalid="!!form.errors.password_confirmation"
                                        placeholder="••••••••"
                                    />
                                    <small v-if="form.errors.password_confirmation" class="text-red-400">
                                        {{ form.errors.password_confirmation }}
                                    </small>
                                </div>

                                <Button
                                    type="submit"
                                    label="Set password"
                                    class="!w-full !rounded-lg !border-[#2563EB] !bg-[#2563EB] !font-bold !tracking-wide"
                                    size="large"
                                    :loading="form.processing"
                                />
                            </form>
                        </template>
                    </IdCardShell>
                </div>

                <!-- School branding footer (Settings → General) -->
                <p
                    v-if="schoolBranding.name"
                    class="mt-3 text-center text-xs"
                    :class="isDark ? 'text-slate-500' : 'text-slate-400'"
                >
                    &copy; 2026 {{ schoolBranding.name }} — by Classly @ DJS
                </p>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* ID-style field labels: tiny uppercase caption above each field (same as Login) */
.id-label {
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #64748b;
}
.id-label--dark {
    color: #94a3b8;
}

/* The email is locked (comes from the invitation), so it reads a little flatter */
.invite-readonly {
    opacity: 0.85;
    cursor: default;
}

/* ---- Lanyard (static), same as the Login card ---------------------------- */
.id-swing {
    position: relative;
}

.id-lace {
    position: absolute;
    left: 50%;
    top: -320px;
    z-index: 4;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 1.7rem;
    height: calc(320px + 0.9rem);
    margin-left: -0.85rem;
    overflow: hidden;
    user-select: none;
    background:
        linear-gradient(
            90deg,
            transparent 0 8%,
            rgba(255, 255, 255, 0.6) 8% 10%,
            transparent 10% 90%,
            rgba(255, 255, 255, 0.6) 90% 92%,
            transparent 92%
        ),
        linear-gradient(90deg, #1b2cc1, #2563eb 50%, #1b2cc1);
    box-shadow: 0 0 6px rgba(2, 30, 84, 0.35);
}

.id-lace__text {
    font-size: 0.55rem;
    font-weight: 800;
    letter-spacing: 0.35em;
    line-height: 1.7rem;
    white-space: nowrap;
    color: rgba(255, 255, 255, 0.85);
    writing-mode: vertical-rl;
    transform: rotate(180deg);
}

/* Metal clip where the lace meets the card slot */
.id-clip {
    position: absolute;
    left: 50%;
    top: 0.3rem;
    z-index: 6;
    width: 1.55rem;
    height: 1.3rem;
    margin-left: -0.775rem;
    border-radius: 0.3rem 0.3rem 0.45rem 0.45rem;
    background: linear-gradient(180deg, #f1f5f9, #94a3b8 55%, #cbd5e1);
    box-shadow:
        0 2px 4px rgba(0, 0, 0, 0.35),
        inset 0 0 0 1px rgba(255, 255, 255, 0.6);
}

.id-clip::after {
    content: '';
    position: absolute;
    left: 50%;
    bottom: 0.25rem;
    width: 0.45rem;
    height: 0.45rem;
    margin-left: -0.225rem;
    border-radius: 50%;
    background: rgba(15, 23, 42, 0.55);
    box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.6);
}

/* Compact mode: tighten the form on short viewports so the ID fits on one screen */
@media (max-height: 860px) {
    .invite-form {
        margin-top: 0.6rem;
        gap: 0.55rem;
    }
}
</style>