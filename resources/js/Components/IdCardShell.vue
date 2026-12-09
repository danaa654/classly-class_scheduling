<script setup>
import { computed } from 'vue';
import { usePage } from '@inertiajs/vue3';

// ID-CARD SHELL — wraps the login / forgot-password faces so they read as a
// school ID: lanyard strap + punched slot, school header band, round "photo"
// holding the CLASSLY logo, name + tagline, and a barcode footer.
// Pure presentation: all form logic stays in AuthFlipCard.vue (default slot).
defineProps({
    isDark: { type: Boolean, default: false },
    // Small label printed in the footer (e.g. "Access ID").
    badge: { type: String, default: 'Access ID' },
});

// School branding is shared globally (Settings → General). Falls back to the
// PAP name used on the landing page when nothing has been configured.
const page = usePage();
const school = computed(() => page.props.schoolBranding ?? { name: null, logoUrl: null });
</script>

<template>
    <div class="id-card" :class="{ 'id-card--dark': isDark }">
        <div class="id-card__clip">
            <span class="id-card__slot" aria-hidden="true"></span>

            <header class="id-card__header">
                <div class="id-card__school">
                    <img v-if="school.logoUrl" :src="school.logoUrl" alt="" class="id-card__school-logo" />
                    <span>{{ school.name || 'Professional Academy of the Philippines' }}</span>
                </div>
            </header>

            <div class="id-card__photo">
                <img src="/logo.png" alt="CLASSLY" />
            </div>

            <div class="id-card__identity">
                <h1 class="id-card__name"><span class="id-card__name-a">CLASS</span><span class="id-card__name-b">LY</span></h1>
                <p class="id-card__tagline">Class Scheduling and Management System</p>
            </div>

            <div class="id-card__body">
                <slot />
            </div>

            <footer class="id-card__footer">
                <span class="id-card__barcode" aria-hidden="true"></span>
                <span class="id-card__badge">{{ badge }}</span>
            </footer>
            <div class="id-card__stripe" aria-hidden="true"></div>
        </div>
    </div>
</template>

<style scoped>
.id-card {
    position: relative;
    height: 100%;
    isolation: isolate;
}

.id-card__clip {
    position: relative;
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow: hidden;
    border-radius: 1.25rem;
    background: #ffffff;
    border: 1px solid rgba(15, 23, 42, 0.08);
    box-shadow:
        0 22px 44px -14px rgba(2, 30, 84, 0.38),
        0 2px 6px rgba(2, 30, 84, 0.12);
}

.id-card--dark .id-card__clip {
    background: #0e1a3a;
    border-color: rgba(255, 255, 255, 0.1);
}

/* Soft holographic sheen across the card. Never intercepts clicks. */
.id-card__clip::after {
    content: '';
    position: absolute;
    inset: 0;
    z-index: 5;
    pointer-events: none;
    background: linear-gradient(
        115deg,
        transparent 34%,
        rgba(255, 255, 255, 0.22) 47%,
        rgba(255, 255, 255, 0.07) 54%,
        transparent 62%
    );
}

/* Punched hole */
.id-card__slot {
    position: absolute;
    left: 50%;
    top: 0.7rem;
    z-index: 2;
    width: 4.2rem;
    height: 0.85rem;
    transform: translateX(-50%);
    border-radius: 999px;
    background: rgba(8, 20, 60, 0.6);
    box-shadow: inset 0 2px 3px rgba(0, 0, 0, 0.55);
}

.id-card__header {
    position: relative;
    padding: 2.3rem 1rem 3rem;
    color: #ffffff;
    text-align: center;
    background:
        radial-gradient(rgba(255, 255, 255, 0.18) 1px, transparent 1.3px) 0 0 / 12px 12px,
        linear-gradient(135deg, #1b2cc1 0%, #2563eb 55%, #0ea5e9 100%);
    border-bottom: 4px solid #ef3340;
}

.id-card__school {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    font-size: 0.58rem;
    font-weight: 700;
    line-height: 1.35;
    letter-spacing: 0.12em;
    text-transform: uppercase;
}

.id-card__school-logo {
    height: 1.5rem;
    width: 1.5rem;
    border-radius: 0.375rem;
    background: #ffffff;
    object-fit: contain;
    padding: 0.1rem;
}

/* Round "photo" holding the logo, overlapping the header band */
.id-card__photo {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 4.8rem;
    height: 4.8rem;
    margin: -2.5rem auto 0;
    border-radius: 50%;
    background: #ffffff;
    border: 4px solid #ffffff;
    box-shadow:
        0 6px 16px rgba(2, 30, 84, 0.28),
        0 0 0 2px #2563eb;
}

.id-card__photo img {
    height: 3.1rem;
    width: 3.1rem;
    object-fit: contain;
}

.id-card__identity {
    margin-top: 0.55rem;
    text-align: center;
}

.id-card__name {
    margin: 0;
    font-family: 'Baloo 2', 'Inter', sans-serif;
    font-size: 1.6rem;
    font-weight: 800;
    line-height: 1;
    letter-spacing: 0.01em;
}

.id-card__name-a {
    color: #1b2cc1;
}

.id-card--dark .id-card__name-a {
    color: #5b9cff;
}

.id-card__name-b {
    color: #ef3340;
}

.id-card__tagline {
    margin: 0.3rem 0 0;
    font-size: 0.68rem;
    font-weight: 600;
    letter-spacing: 0.03em;
    color: #2563eb;
}

.id-card--dark .id-card__tagline {
    color: #5b9cff;
}

.id-card__body {
    display: flex;
    flex: 1;
    flex-direction: column;
    justify-content: center;
    padding: 0.8rem 1.4rem 0.9rem;
}

.id-card__footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding: 0.55rem 1.25rem 0.65rem;
    border-top: 1px dashed rgba(100, 116, 139, 0.4);
    color: #0f172a;
}

.id-card--dark .id-card__footer {
    color: #cbd5e1;
    border-top-color: rgba(203, 213, 225, 0.25);
}

.id-card__barcode {
    height: 1.5rem;
    width: 6.5rem;
    opacity: 0.75;
    background: repeating-linear-gradient(
        90deg,
        currentColor 0 2px,
        transparent 2px 4px,
        currentColor 4px 5px,
        transparent 5px 8px,
        currentColor 8px 11px,
        transparent 11px 13px
    );
}

.id-card__badge {
    font-size: 0.6rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #64748b;
}

.id-card--dark .id-card__badge {
    color: #94a3b8;
}

.id-card__stripe {
    height: 0.5rem;
    background: linear-gradient(90deg, #1b2cc1 0 70%, #ef3340 70% 100%);
}

/* Compact mode: shorter viewports (small laptops, landscape phones). */
@media (max-height: 760px) {
    .id-card__header {
        padding: 2rem 1rem 2.6rem;
    }
    .id-card__photo {
        width: 4rem;
        height: 4rem;
        margin-top: -2.1rem;
    }
    .id-card__photo img {
        height: 2.5rem;
        width: 2.5rem;
    }
    .id-card__name {
        font-size: 1.4rem;
    }
    .id-card__body {
        padding: 0.5rem 1.4rem 0.6rem;
    }
}

@media (max-height: 640px) {
    .id-card__photo {
        display: none;
    }
    .id-card__header {
        padding-bottom: 0.9rem;
    }
    .id-card__identity {
        margin-top: 0.6rem;
    }
}
</style>