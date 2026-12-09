<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue';
import { useForm, usePage } from '@inertiajs/vue3';
import InputText from 'primevue/inputtext';
import Password from 'primevue/password';
import Checkbox from 'primevue/checkbox';
import Button from 'primevue/button';
import Message from 'primevue/message';
import IdCardShell from '@/Components/IdCardShell.vue';

const props = defineProps({
    // Which face shows first: 'login' or 'forgot-password'.
    initialFace: {
        type: String,
        default: 'login',
    },
    isDark: {
        type: Boolean,
        default: false,
    },
    loginStatus: {
        type: String,
        default: null,
    },
    forgotStatus: {
        type: String,
        default: null,
    },
    // Show the lanyard above the ID. Turn off where there's content above
    // the card (e.g. the standalone /forgot-password page) so the lace
    // doesn't cross it.
    hang: {
        type: Boolean,
        default: true,
    },
});

const flipped = ref(props.initialFace === 'forgot-password');

// Keep the card in sync if the page is reached fresh via a direct
// route visit (e.g. someone bookmarks /forgot-password).
watch(
    () => props.initialFace,
    (face) => {
        flipped.value = face === 'forgot-password';
    }
);

const showForgotPassword = () => {
    flipped.value = true;
};

const showLogin = () => {
    flipped.value = false;
};

const loginForm = useForm({
    email: '',
    password: '',
    remember: false,
});

const submitLogin = () => {
    loginForm.post(route('login'), {
        onFinish: () => loginForm.reset('password'),
    });
};

// LIVE RATE-LIMIT COUNTDOWN — the backend's "Too many login attempts.
// Please try again in :seconds seconds." message (see LoginRequest::
// ensureIsNotRateLimited()) is a static string frozen at the moment
// of the failed request; it never counted down on its own and the
// only way to see an updated number was to resubmit/refresh. This
// parses the seconds out of that message once, then ticks a local
// timer down every second and clears the error (re-enabling the
// form) the moment it reaches zero, without another request.
const throttleSecondsRemaining = ref(null);
let throttleInterval = null;

const parseThrottleSeconds = (message) => {
    const match = message?.match(/(\d+)\s+seconds?/);
    return match ? parseInt(match[1], 10) : null;
};

const clearThrottleCountdown = () => {
    if (throttleInterval) {
        clearInterval(throttleInterval);
        throttleInterval = null;
    }
    throttleSecondsRemaining.value = null;
};

const startThrottleCountdown = (seconds) => {
    clearThrottleCountdown();
    throttleSecondsRemaining.value = seconds;
    throttleInterval = setInterval(() => {
        if (throttleSecondsRemaining.value <= 1) {
            clearThrottleCountdown();
            loginForm.clearErrors('email');
        } else {
            throttleSecondsRemaining.value -= 1;
        }
    }, 1000);
};

watch(
    () => loginForm.errors.email,
    (message) => {
        const seconds = parseThrottleSeconds(message);
        if (seconds) {
            startThrottleCountdown(seconds);
        } else {
            clearThrottleCountdown();
        }
    }
);

onBeforeUnmount(clearThrottleCountdown);

// What the error banner actually shows: while the countdown is
// running, the live ticking count; otherwise, whatever the backend
// last sent (invalid credentials, validation errors, etc.).
const loginEmailError = computed(() =>
    throttleSecondsRemaining.value !== null
        ? `Too many login attempts. Please try again in ${throttleSecondsRemaining.value} second${throttleSecondsRemaining.value === 1 ? '' : 's'}.`
        : loginForm.errors.email
);

const forgotForm = useForm({
    email: '',
});

const submitForgot = () => {
    forgotForm.post(route('password.email'));
};

const inputClass = computed(() =>
    props.isDark
        ? '!text-white placeholder:!text-slate-500'
        : '!text-[#1E293B] placeholder:!text-slate-400'
);

// Static lanyard print (no movement — purely decorative).
const laceText = 'CLASSLY • '.repeat(8);

// Flat, ID-style field box (replaces the old neumorphic inset look).
const fieldClass = computed(() =>
    props.isDark
        ? '!rounded-lg !border !border-white/15 !bg-white/5'
        : '!rounded-lg !border !border-slate-300 !bg-slate-50'
);

// SCHOOL BRANDING — shared globally by HandleInertiaRequests from
// Settings → General. Kept separate from CLASSLY's own system
// branding (logo/name/tagline) shown above in each card face.
const page = usePage();
const schoolBranding = computed(() => page.props.schoolBranding ?? { name: null, logoUrl: null });
</script>

<template>
    <div class="auth-flip-scene mx-auto w-full max-w-[24rem]">
        <div class="id-swing">
        <template v-if="hang">
            <div class="id-lace" aria-hidden="true">
                <span class="id-lace__text">{{ laceText }}</span>
            </div>
            <span class="id-clip" aria-hidden="true"></span>
        </template>
        <div class="auth-flip-card" :class="{ 'is-flipped': flipped }">
            <!-- Front face: Login -->
            <div class="auth-flip-face auth-flip-face--front">
                <IdCardShell :is-dark="isDark" badge="Access ID">
                    <h2 class="text-lg font-bold leading-tight" :class="isDark ? 'text-white' : 'text-[#1E293B]'">Welcome back</h2>
                    <p class="mt-0.5 text-xs" :class="isDark ? 'text-slate-300' : 'text-slate-500'">
                        Sign in to access your CLASSLY dashboard.
                    </p>

                    <Message
                        v-if="loginStatus"
                        severity="success"
                        :closable="false"
                        class="mt-3"
                        :class="isDark ? '!border-emerald-400/30 !bg-emerald-400/10 !text-emerald-200' : '!border-emerald-600/20 !bg-emerald-50 !text-emerald-700'"
                    >
                        {{ loginStatus }}
                    </Message>

                    <form class="auth-card-form mt-4 flex flex-col gap-3.5" @submit.prevent="submitLogin">
                        <Message
                            v-if="loginEmailError"
                            severity="error"
                            :closable="false"
                            :class="isDark ? '!border-red-400/30 !bg-red-400/10 !text-red-200' : '!border-red-300 !bg-red-50 !text-red-700'"
                        >
                            {{ loginEmailError }}
                        </Message>

                        <div class="flex flex-col gap-1.5">
                            <label for="email" class="id-label" :class="{ 'id-label--dark': isDark }">Email</label>
                            <InputText
                                id="email"
                                v-model="loginForm.email"
                                type="email"
                                autocomplete="username"
                                :autofocus="!flipped"
                                :class="['w-full', fieldClass, inputClass]"
                                :invalid="!!loginForm.errors.email"
                                placeholder="you@classly.local"
                            />
                        </div>

                        <div class="flex flex-col gap-1.5">
                            <label for="password" class="id-label" :class="{ 'id-label--dark': isDark }">Password</label>
                            <Password
                                id="password"
                                v-model="loginForm.password"
                                :feedback="false"
                                toggleMask
                                autocomplete="current-password"
                                :inputClass="['w-full', fieldClass, inputClass]"
                                class="w-full"
                                :invalid="!!loginForm.errors.password"
                                placeholder="••••••••"
                            />
                            <small v-if="loginForm.errors.password" class="text-red-400">
                                {{ loginForm.errors.password }}
                            </small>
                        </div>

                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <Checkbox v-model="loginForm.remember" inputId="remember" binary />
                                <label for="remember" class="text-sm" :class="isDark ? 'text-slate-300' : 'text-slate-600'">Remember me</label>
                            </div>
                            <button
                                type="button"
                                class="text-sm hover:underline"
                                :class="isDark ? 'text-[#5B9CFF]' : 'text-[#2563EB]'"
                                @click="showForgotPassword"
                            >
                                Forgot password?
                            </button>
                        </div>

                        <Button
                            type="submit"
                            :label="throttleSecondsRemaining !== null ? `Try again in ${throttleSecondsRemaining}s` : 'Login'"
                            class="!w-full !rounded-lg !border-[#2563EB] !bg-[#2563EB] !font-bold !tracking-wide"
                            size="large"
                            :loading="loginForm.processing"
                            :disabled="throttleSecondsRemaining !== null"
                        />
                    </form>
                </IdCardShell>
            </div>

            <!-- Back face: Forgot password -->
            <div class="auth-flip-face auth-flip-face--back">
                <IdCardShell :is-dark="isDark" badge="Password Reset">
                    <h2 class="text-lg font-bold leading-tight" :class="isDark ? 'text-white' : 'text-[#1E293B]'">Forgot your password?</h2>
                    <p class="mt-0.5 text-xs" :class="isDark ? 'text-slate-300' : 'text-slate-500'">
                        Enter your email and we'll send you a link to reset it.
                    </p>

                    <Message
                        v-if="forgotStatus"
                        severity="success"
                        :closable="false"
                        class="mt-3"
                        :class="isDark ? '!border-emerald-400/30 !bg-emerald-400/10 !text-emerald-200' : '!border-emerald-600/20 !bg-emerald-50 !text-emerald-700'"
                    >
                        {{ forgotStatus }}
                    </Message>

                    <form class="auth-card-form mt-4 flex flex-col gap-3.5" @submit.prevent="submitForgot">
                        <div class="flex flex-col gap-1.5">
                            <label for="forgot-email" class="id-label" :class="{ 'id-label--dark': isDark }">Email</label>
                            <InputText
                                id="forgot-email"
                                v-model="forgotForm.email"
                                type="email"
                                autocomplete="username"
                                :autofocus="flipped"
                                :class="['w-full', fieldClass, inputClass]"
                                :invalid="!!forgotForm.errors.email"
                                placeholder="you@classly.local"
                            />
                            <small v-if="forgotForm.errors.email" class="text-red-400">
                                {{ forgotForm.errors.email }}
                            </small>
                        </div>

                        <Button
                            type="submit"
                            label="Email Password Reset Link"
                            class="!w-full !rounded-lg !border-[#2563EB] !bg-[#2563EB] !font-bold !tracking-wide"
                            size="large"
                            :loading="forgotForm.processing"
                        />

                        <button
                            type="button"
                            class="text-center text-sm transition-colors"
                            :class="isDark ? 'text-slate-400 hover:text-[#5B9CFF]' : 'text-slate-500 hover:text-[#2563EB]'"
                            @click="showLogin"
                        >
                            Back to login
                        </button>
                    </form>
                </IdCardShell>
            </div>
        </div>
        </div>

        <!-- School branding footer (Settings → General) — separate from CLASSLY's own branding above -->
        <p
            v-if="schoolBranding.name"
            class="mt-3 text-center text-xs"
            :class="isDark ? 'text-slate-500' : 'text-slate-400'"
        >
            &copy; 2026 {{ schoolBranding.name }} — by Classly @ DJS
        </p>
    </div>
</template>

<style scoped>
/* ID-style field labels: tiny uppercase caption above each field */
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

/* ---- Lanyard (static) ----------------------------------------------------
   The lace comes down from above the top edge of the screen into a metal
   clip on the card's slot. perspective lives on this wrapper so the
   front/back flip keeps its 3D depth. Nothing here moves on its own. */
.id-swing {
    position: relative;
    perspective: 1800px;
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

/* Compact mode: tighten the form on short viewports */
@media (max-height: 860px) {
    .auth-card-form {
        margin-top: 0.6rem;
        gap: 0.6rem;
    }
}
</style>