<script setup>
import { computed, onMounted, ref } from "vue";

const API_BASE = import.meta.env.VITE_FRAPPE_API_BASE || "https://office.sydani.org";
const CONTACT_BASE = import.meta.env.VITE_CONTACT_BASE_URL || window.location.origin;
const LOGO_URL =
  import.meta.env.VITE_SYDANI_LOGO_URL ||
  "https://office.sydani.org/files/Adobe%20Express%20-%20file.png";
const BRAND_LABEL = import.meta.env.VITE_BRAND_LABEL || "Sydani Digital Contact";

const loading = ref(true);
const contact = ref(null);
const errorStatus = ref("");
const errorMessage = ref("");
const formerEmployeeName = ref("");
const manualSlug = ref("");

const slug = computed(() => {
  const path = window.location.pathname || "";
  const parts = path.split("/").filter(Boolean);

  if (parts[0] === "c" && parts[1]) {
    return decodeURIComponent(parts[1]);
  }

  return "";
});

const initials = computed(() => {
  if (!contact.value?.name) {
    return "S";
  }

  return contact.value.name
    .split(" ")
    .filter(Boolean)
    .slice(0, 2)
    .map((part) => part[0])
    .join("")
    .toUpperCase();
});

const hasSocials = computed(() => {
  return Boolean(contact.value?.links?.linkedin || contact.value?.links?.twitter);
});

async function loadContact() {
  loading.value = true;
  contact.value = null;
  errorStatus.value = "";
  errorMessage.value = "";
  formerEmployeeName.value = "";

  const currentSlug = slug.value;

  if (!currentSlug) {
    loading.value = false;
    errorStatus.value = "not_found";
    errorMessage.value = "Enter the contact slug from the card or QR code.";
    return;
  }

  try {
    const response = await fetch(
      `${API_BASE}/api/method/sydani.public_contacts.get_public_contact?slug=${encodeURIComponent(
        currentSlug
      )}`
    );

    const payload = await response.json();
    const message = payload.message || payload;

    if (message.success && message.contact) {
      contact.value = message.contact;
      loading.value = false;
      return;
    }

    errorStatus.value = message.status || "not_found";
    errorMessage.value = message.message || "Contact not found";
    formerEmployeeName.value = message.name || "";
    loading.value = false;
  } catch (error) {
    errorStatus.value = "error";
    errorMessage.value = "Unable to load this contact. Please try again later.";
    loading.value = false;
  }
}

function openManualSlug() {
  const cleanedSlug = manualSlug.value.trim();

  if (!cleanedSlug) {
    return;
  }

  window.location.href = `/c/${encodeURIComponent(cleanedSlug)}`;
}

async function shareContact() {
  const shareUrl = contact.value?.share_url || `${CONTACT_BASE}/c/${slug.value}`;
  const shareTitle = contact.value?.name
    ? `${contact.value.name} - Sydani Group`
    : "Sydani Contact";

  if (navigator.share) {
    try {
      await navigator.share({
        title: shareTitle,
        text: "View this Sydani contact card.",
        url: shareUrl,
      });
      return;
    } catch (error) {
      // User cancelled share. Fall back to copy.
    }
  }

  try {
    await navigator.clipboard.writeText(shareUrl);
    alert("Contact link copied.");
  } catch (error) {
    window.prompt("Copy contact link:", shareUrl);
  }
}

function openUrl(url) {
  if (!url) {
    return;
  }

  window.open(url, "_blank", "noopener,noreferrer");
}

function formatPhoneForTel(phone) {
  return String(phone || "").replace(/[^\d+]/g, "");
}

onMounted(loadContact);
</script>

<template>
  <main class="contact-page">
    <section class="contact-shell">
      <div class="contact-bg-pattern"></div>

      <div class="brand-row">
        <img :src="LOGO_URL" alt="Sydani Group logo" class="brand-logo" />
        <span>{{ BRAND_LABEL }}</span>
      </div>

      <button
        v-if="contact"
        type="button"
        class="share-button"
        aria-label="Share contact"
        title="Share contact"
        @click="shareContact"
      >
        <svg
          viewBox="0 0 24 24"
          aria-hidden="true"
          focusable="false"
          class="share-icon"
        >
          <path
            d="M18 16.08c-.76 0-1.44.30-1.96.77L8.91 12.7c.05-.22.09-.45.09-.7s-.04-.48-.09-.7l7.05-4.11A2.99 2.99 0 0 0 18 8a3 3 0 1 0-3-3c0 .25.04.48.09.7L8.04 9.81A3 3 0 1 0 8.04 14.2l7.12 4.18c-.04.19-.06.39-.06.59a2.9 2.9 0 1 0 2.9-2.89Z"
            fill="currentColor"
          />
        </svg>
      </button>

      <div v-if="loading" class="state-card">
        <div class="loader"></div>
        <h1>Loading contact</h1>
        <p>Please wait while we retrieve this Sydani contact card.</p>
      </div>

      <div v-else-if="errorStatus === 'former_employee'" class="state-card">
        <div class="state-icon warning">!</div>
        <h1>Contact no longer active</h1>
        <p>
          {{ formerEmployeeName || "This person" }} is no longer an employee of Sydani Group.
        </p>
        <p class="state-note">
          Please contact Sydani Group directly if you need assistance.
        </p>

        <a class="state-primary-link" href="https://sydani.org" target="_blank" rel="noopener">
          Visit Sydani Group
        </a>
      </div>

      <div v-else-if="errorStatus" class="state-card">
        <div class="state-icon">?</div>
        <h1>Contact not found</h1>
        <p>
          The contact link may be incorrect. If you have the slug from the card, enter it below.
        </p>

        <form class="slug-form" @submit.prevent="openManualSlug">
          <input
            v-model="manualSlug"
            type="text"
            inputmode="text"
            autocomplete="off"
            placeholder="Enter slug, e.g. iKz7i"
            aria-label="Contact slug"
          />
          <button type="submit">Open</button>
        </form>
      </div>

      <template v-else-if="contact">
        <header class="profile-header">
          <div class="avatar-wrap">
            <img
              v-if="contact.image"
              :src="contact.image"
              :alt="`${contact.name} profile photo`"
              class="avatar"
            />
            <div v-else class="avatar initials-avatar">
              {{ initials }}
            </div>
          </div>

          <h1>{{ contact.name }}</h1>
          <p class="profile-subtitle">
            <span v-if="contact.position_title">{{ contact.position_title }}</span>
            <span v-if="contact.position_title"> • </span>
            <span class="brand-accent">Sydani Group</span>
          </p>

          <div class="quick-actions" aria-label="Quick contact actions">
            <a
              v-if="contact.email"
              :href="`mailto:${contact.email}`"
              aria-label="Send email"
              title="Email"
            >
              ✉
            </a>

            <a
              v-if="contact.phone"
              :href="`tel:${contact.phone_tel || formatPhoneForTel(contact.phone)}`"
              aria-label="Call phone"
              title="Phone"
            >
              ☎
            </a>

            <button
              v-if="contact.website"
              type="button"
              aria-label="Open website"
              title="Website"
              @click="openUrl(contact.website)"
            >
              🌐
            </button>

            <button
              v-if="contact.links?.twitter"
              type="button"
              aria-label="Open X or Twitter"
              title="X"
              @click="openUrl(contact.links.twitter)"
            >
              𝕏
            </button>

            <button
              v-if="contact.links?.linkedin"
              type="button"
              aria-label="Open LinkedIn"
              title="LinkedIn"
              @click="openUrl(contact.links.linkedin)"
            >
              in
            </button>
          </div>
        </header>

        <a
          v-if="contact.vcard_url"
          class="save-card"
          :href="contact.vcard_url"
          target="_blank"
          rel="noopener"
        >
          <span class="save-icon">▣</span>
          <span>Save to your Contacts</span>
        </a>

        <section class="about-section">
          <h2>About Sydani</h2>
          <p>{{ contact.about_sydani }}</p>
        </section>

        <section class="contact-list" aria-label="Contact details">
          <a
            v-if="contact.phone"
            class="contact-row"
            :href="`tel:${contact.phone_tel || formatPhoneForTel(contact.phone)}`"
          >
            <span class="row-icon">☎</span>
            <span>{{ contact.phone }}</span>
          </a>

          <a v-if="contact.email" class="contact-row" :href="`mailto:${contact.email}`">
            <span class="row-icon">✉</span>
            <span>{{ contact.email }}</span>
          </a>

          <a
            v-if="contact.website"
            class="contact-row"
            :href="contact.website"
            target="_blank"
            rel="noopener"
          >
            <span class="row-icon">🌐</span>
            <span>{{ contact.website }}</span>
          </a>
        </section>

        <section
          v-if="contact.hq_address"
          class="map-card"
          role="button"
          tabindex="0"
          @click="openUrl(contact.map_address)"
          @keydown.enter="openUrl(contact.map_address)"
        >
          <div class="map-address">
            <span class="row-icon">📍</span>
            <span>{{ contact.hq_address }}</span>
          </div>

          <div class="map-preview">
            <div class="map-grid"></div>
            <div class="map-pin">
              <img :src="LOGO_URL" alt="Sydani Group logo" />
            </div>
            <span class="map-label">Open map</span>
          </div>
        </section>

        <section v-if="hasSocials" class="social-list">
          <a
            v-if="contact.links?.linkedin"
            class="social-row"
            :href="contact.links.linkedin"
            target="_blank"
            rel="noopener"
          >
            <span class="social-icon">in</span>
            <span>LinkedIn</span>
          </a>

          <a
            v-if="contact.links?.twitter"
            class="social-row"
            :href="contact.links.twitter"
            target="_blank"
            rel="noopener"
          >
            <span class="social-icon">𝕏</span>
            <span>X / Twitter</span>
          </a>
        </section>

        <footer class="footer-brand">
          <div class="footer-mark">
            <img :src="LOGO_URL" alt="Sydani Group logo" />
          </div>
          <p>Digital Contact Cards for Sydani Group</p>
        </footer>

      </template>
    </section>
  </main>
</template>