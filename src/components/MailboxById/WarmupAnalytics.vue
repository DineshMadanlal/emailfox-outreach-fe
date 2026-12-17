<template>
  <div class="warmup-analytics-page">
    <WarmupBlockedBanner
      :mailboxByJson="mailboxByJson"
      :warmupDetails="mailboxWarmupDetails"

      @unblockWarmup="$emit('unblockWarmup')"
    />

    <WarmupDetails
      :mailboxByJson="mailboxByJson"
      :mailboxWarmupDetails="mailboxWarmupDetails"

      @reloadApiCalls="$emit('reloadApiCalls')"
    />

    <!-- Warmup Identifiers Banner -->
    <div
      v-if="canAccessSettings"
      class="warmup-identifiers-banner"
    >
      <p class="banner-description-text">
        Use warmup identifiers to create filters in Gmail, Outlook, or other email providers
        and automatically archive or delete warmup emails.
      </p>

      <router-link
        to="/settings/warmup-identifiers"
        class="view-identifiers-link"
      >
        View Warmup Identifiers
      </router-link>
    </div>

    <WarmupStats
      :mailboxByJson="mailboxByJson"
    />

    <WarmupGrowthPlacement
      :mailboxId="mailboxByJson.id"
    />

    <div class="mailbox-health-esp-container">
      <MailboxHealth
        v-if="false"
        :mailboxId="mailboxByJson.id"
        class="mailbox-health-analytics"
      />

      <WarmupEspBreakdown
        :mailboxId="mailboxByJson.id"
      />
    </div>
  </div>
</template>

<script>
// vue
import { defineComponent } from 'vue';

// composables
import { usePermissions } from 'src/composables/usePermissions';

// Components
import WarmupStats from 'components/Warmup/WarmupStats.vue';
import WarmupDetails from 'components/Warmup/WarmupDetails.vue';
import MailboxHealth from 'components/Warmup/MailboxHealth.vue';
import WarmupEspBreakdown from 'components/Warmup/WarmupEspBreakdown.vue';
import WarmupGrowthPlacement from 'components/Warmup/WarmupGrowthPlacement.vue';
import WarmupBlockedBanner from 'components/MailboxById/WarmupBlockedBanner.vue';

export default defineComponent({
  name: 'MailboxByIdWarmupAnalytics',

  emits: ['unblockWarmup', 'reloadApiCalls'],

  components: {
    WarmupDetails,
    WarmupStats,
    MailboxHealth,
    WarmupEspBreakdown,
    WarmupGrowthPlacement,
    WarmupBlockedBanner,
  },

  props: {
    mailboxByJson: {
      type: Object,
      default: () => ({}),
    },
    mailboxWarmupDetails: {
      type: Object,
      default: () => ({}),
    },
  },

  setup() {
    const { canAccessSettings } = usePermissions();

    return {
      canAccessSettings,
    };
  },
});
</script>

<style lang="scss" scoped>
.warmup-analytics-page {
  width: 100%;

  display: grid;
  grid-row-gap: 32px;

  // xs max
  @media (max-width: $breakpoint-xs-max) {
    gap: 16px;
  }

  .warmup-identifiers-banner {
    width: 100%;
    max-width: 787px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    padding: 14px 16px;
    border-radius: 6px;
    background-color: rgba($color: var(--grey-50-rgb), $alpha: 0.45);
    border: 1px solid $grey-50;

    @media (max-width: $breakpoint-xs-max) {
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
    }

    .banner-description-text {
      color: $grey-800;
      font-size: 13px;
      line-height: 18px;
      margin: 0;
    }

    .view-identifiers-link {
      color: $primary;
      font-size: 13px;
      font-weight: 500;
      text-decoration: none;
      white-space: nowrap;
      flex-shrink: 0;

      &:hover {
        text-decoration: underline;
      }
    }
  }

  .mailbox-health-esp-container {
    display: flex;
    gap: 32px;

    .mailbox-health-analytics {
      max-width: 492px;

      // lg min
      @media (min-width: $breakpoint-lg-min) {
        max-width: 40%;
      }
    }

    // xs max
    @media (max-width: $breakpoint-xs-max) {
      flex-direction: column;
      gap: 16px;
    }
  }
}
</style>
