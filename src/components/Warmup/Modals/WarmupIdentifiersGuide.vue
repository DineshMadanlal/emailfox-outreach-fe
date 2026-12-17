<template>
  <q-card
    flat
    class="app-modal-card warmup-identifiers-guide-card"
  >
    <!-- Header -->
    <div class="app-modal-header">
      <div class="header-title-block">
        <h4 class="modal-header-text">
          How to Filter Warmup Emails
        </h4>
        <p class="modal-subtitle-text">
          Set up a filter in your email provider to keep warmup emails out of your primary inbox.
        </p>
      </div>

      <q-space />

      <q-btn
        flat
        round
        dense
        v-close-popup
        color="negative"
        class="app-negative-button"
        @click="$emit('closeModal')"
      >
        <LocalSvgIcon
          image="close"
          classes="app-negative-icon"
        />
      </q-btn>
    </div>

    <!-- Body -->
    <div class="app-modal-content guide-modal-content custom-scrollbar">
      <!-- Quick Copy Filter Box -->
      <div
        v-if="filterQueryString"
        class="filter-copy-box"
      >
        <div class="filter-copy-header">
          <span class="filter-copy-label">
            Workspace Filter String ({{ identifiers.length }}
            {{ identifiers.length === 1 ? 'identifier' : 'identifiers' }})
          </span>

          <q-btn
            flat
            dense
            no-caps
            size="sm"
            color="primary"
            class="copy-filter-btn"
            label="Copy"
            @click="$emit('copyAll')"
          />
        </div>

        <div class="filter-string-preview">
          {{ filterQueryString }}
        </div>
      </div>

      <!-- Provider Tabs -->
      <q-tabs
        v-model="activeProvider"
        dense
        no-caps
        align="left"
        class="app-tabs guide-provider-tabs"
        active-color="primary"
        indicator-color="primary"
      >
        <q-tab
          name="google"
          label="Google (Gmail)"
        />
        <q-tab
          name="outlook"
          label="Outlook"
        />
      </q-tabs>

      <q-tab-panels
        v-model="activeProvider"
        animated
        class="guide-tab-panels"
      >
        <!-- Google / Gmail Instructions -->
        <q-tab-panel
          name="google"
          class="q-pa-none"
        >
          <ol class="guide-steps-list">
            <li>
              <strong>Open Gmail Settings:</strong>
              Click the <strong>Settings (gear)</strong> icon →
              <strong>See all settings</strong> →
              <strong>Filters and Blocked Addresses</strong> →
              <strong>Create a new filter</strong>.
            </li>
            <li>
              <strong>Paste your identifiers:</strong>
              In the <strong>Has the words</strong> field, paste your workspace filter string
              (<code>id1 OR id2 OR ...</code>) using the <strong>Copy</strong> button above.
            </li>
            <li>
              <strong>Create the filter:</strong>
              Click <strong>Create filter</strong> at the bottom of the search popup.
            </li>
            <li>
              <strong>Choose actions:</strong>
              Check <strong>Skip the Inbox (Archive it)</strong> and optionally check
              <strong>Mark as read</strong> or <strong>Apply the label</strong> (e.g.
              <code>Warmup</code>).
            </li>
            <li>
              <strong>Save:</strong>
              Click <strong>Create filter</strong> to apply it to all incoming warmup emails.
            </li>
          </ol>

          <div class="guide-tip-box">
            <strong>Tip:</strong> Choose <strong>Archive</strong> instead of
            <strong>Delete</strong> so warmup replies and threads continue naturally while keeping
            your inbox clean.
          </div>
        </q-tab-panel>

        <!-- Outlook Instructions -->
        <q-tab-panel
          name="outlook"
          class="q-pa-none"
        >
          <ol class="guide-steps-list">
            <li>
              <strong>Open Outlook Rules:</strong>
              Open Outlook on the web, click <strong>Settings (gear)</strong> →
              <strong>Mail</strong> → <strong>Rules</strong> → <strong>Add new rule</strong>.
            </li>
            <li>
              <strong>Name your rule:</strong>
              Enter a recognizable name such as <code>Filter Warmup Emails</code>.
            </li>
            <li>
              <strong>Add condition:</strong>
              Under <strong>Add a condition</strong>, select
              <strong>Subject or body includes</strong> and add your workspace warmup
              identifiers.
            </li>
            <li>
              <strong>Add action:</strong>
              Under <strong>Add an action</strong>, select <strong>Move to</strong> →
              <strong>Archive</strong> (or a dedicated <code>Warmup</code> folder), and optionally
              add <strong>Mark as read</strong>.
            </li>
            <li>
              <strong>Save the rule:</strong>
              Click <strong>Save</strong> to automatically route matching warmup emails out of
              your inbox.
            </li>
          </ol>

          <div class="guide-tip-box">
            <strong>Note:</strong> Since your workspace uses multiple rotating identifiers, make
            sure all identifiers are included in the rule condition.
          </div>
        </q-tab-panel>
      </q-tab-panels>
    </div>

    <!-- Footer -->
    <div class="app-modal-footer guide-modal-footer">
      <q-space />

      <q-btn
        flat
        no-caps
        unelevated
        v-close-popup
        color="primary"
        class="light-primary-btn"
        label="Close"
        @click="$emit('closeModal')"
      />
    </div>
  </q-card>
</template>

<script>
// vue
import { defineComponent, ref, computed } from 'vue';

export default defineComponent({
  name: 'WarmupIdentifiersGuide',

  emits: ['copyAll', 'closeModal'],

  props: {
    identifiers: {
      type: Array,
      default: () => [],
    },
  },

  setup(props) {
    const activeProvider = ref('google');

    const filterQueryString = computed(() => (
      Array.isArray(props.identifiers) ? props.identifiers.join(' OR ') : ''
    ));

    return {
      activeProvider,
      filterQueryString,
    };
  },
});
</script>

<style lang="scss" scoped>
.warmup-identifiers-guide-card {
  position: relative;
  width: 100%;
  max-width: 560px;

  @media (min-width: $breakpoint-sm-min) {
    width: 560px;
    min-height: 100%;
    display: flex;
    flex-direction: column;
  }

  @media (min-width: 601px) {
    border-radius: 8px 0px 0px 8px !important;
  }

  .app-modal-header {
    align-items: flex-start;

    .header-title-block {
      display: flex;
      flex-direction: column;
      gap: 4px;

      .modal-subtitle-text {
        font-size: 13px;
        color: $grey;
        line-height: 18px;
        margin: 0;
      }
    }
  }

  .guide-modal-content {
    flex: 1;
    overflow-y: auto;

    .filter-copy-box {
      padding: 12px 14px;
      border-radius: 6px;
      background-color: rgba($color: var(--grey-50-rgb), $alpha: 0.45);
      border: 1px solid $grey-50;
      margin-bottom: 20px;

      .filter-copy-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 8px;

        .filter-copy-label {
          font-size: 12px;
          font-weight: 600;
          color: $grey-700;
        }

        .copy-filter-btn {
          font-size: 12px;
          font-weight: 500;
          padding: 2px 8px;
          background-color: rgba($color: var(--primary-rgb), $alpha: 0.08);
          border-radius: 4px;
        }
      }

      .filter-string-preview {
        font-family: monospace;
        font-size: 12px;
        line-height: 18px;
        color: $black;
        word-break: break-word;
        background-color: $white;
        padding: 8px 10px;
        border-radius: 4px;
        border: 1px solid $grey-50;
      }
    }

    .guide-provider-tabs {
      border-bottom: 1px solid $grey-50;
      margin-bottom: 16px;
    }

    .guide-tab-panels {
      background: transparent;
    }

    .guide-steps-list {
      margin: 0;
      padding-left: 18px;
      color: $grey-800;
      font-size: 13px;
      line-height: 20px;

      li + li {
        margin-top: 12px;
      }

      code {
        background-color: rgba($color: var(--grey-50-rgb), $alpha: 0.7);
        padding: 1px 5px;
        border-radius: 3px;
        font-size: 12px;
        color: $black;
      }
    }

    .guide-tip-box {
      margin-top: 18px;
      padding: 12px 14px;
      border-radius: 6px;
      background-color: rgba($color: var(--primary-rgb), $alpha: 0.05);
      border: 1px solid rgba($color: var(--primary-rgb), $alpha: 0.14);
      font-size: 13px;
      line-height: 19px;
      color: $grey-800;
    }
  }

  .guide-modal-footer {
    border-top: 1px solid $grey-50;
  }
}
</style>
