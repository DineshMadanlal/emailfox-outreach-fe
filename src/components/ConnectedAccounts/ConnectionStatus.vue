<template>
  <div
    :class="[
      `linkedin-status ${statusJson.color}`,
      { 'is-clickable': clickable && !loading },
    ]"
  >
    <div
      class="status-text"
      @click="onStatusClick"
    >
      <template v-if="loading">
        <span class="status-loading-content">
          <q-spinner-dots size="14px" />
          <span>Reconnecting...</span>
        </span>
      </template>

      <template v-else-if="clickable && hoverLabel">
        <span class="status-swap-wrapper">
          <span class="default-label">{{ statusJson.label }}</span>
          <span class="hover-label">{{ hoverLabel }}</span>
        </span>
      </template>

      <template v-else>
        {{ statusJson.label }}
      </template>

      <AppTooltip
        v-if="tooltipText"
        :content="tooltipText"
      />
    </div>
  </div>
</template>
<script>
// vue
import { defineComponent, computed } from 'vue';

// components
import AppTooltip from 'components/General/AppTooltip.vue';

// constants
import { CONNECTED_ACCOUNT_STATUS } from 'src/boot/campaign-constants';

export default defineComponent({
  name: 'ConnectionStatus',

  emits: ['click'],

  components: {
    AppTooltip,
  },

  props: {
    status: {
      type: String,
      required: true,
    },
    tooltipText: {
      type: String,
      default: '',
    },
    clickable: {
      type: Boolean,
      default: false,
    },
    hoverLabel: {
      type: String,
      default: '',
    },
    loading: {
      type: Boolean,
      default: false,
    },
  },

  setup(props, { emit }) {
    // computed
    const statusJson = computed(() => CONNECTED_ACCOUNT_STATUS[props.status] || {});

    // methods
    const onStatusClick = (event) => {
      if (props.clickable && !props.loading) {
        emit('click', event);
      }
    };

    return {
      // computed
      statusJson,

      // methods
      onStatusClick,
    };
  },
});
</script>

<style lang="scss" scoped>
.linkedin-status {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;

  .status-text {
    font-size: 14px;
    font-weight: 500;
    padding: 4px 8px;
    border-radius: 4px;
    transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;

    .status-loading-content {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .status-swap-wrapper {
      display: inline-grid;
      place-items: center;

      .default-label,
      .hover-label {
        grid-area: 1 / 1;
        transition: opacity 0.15s ease;
        white-space: nowrap;
      }

      .hover-label {
        opacity: 0;
      }
    }
  }

  &.is-clickable {
    .status-text {
      cursor: pointer;

      &:hover {
        color: $primary !important;
        background-color: rgba(var(--primary-rgb), 0.08) !important;
        border-color: rgba(var(--primary-rgb), 0.25) !important;

        .status-swap-wrapper {
          .default-label {
            opacity: 0;
          }

          .hover-label {
            opacity: 1;
          }
        }
      }
    }
  }

  // positive
  &.positive {
    .status-text {
      color: $positive;
      background-color: rgba(var(--positive-rgb), 0.05);
      border: 1px solid rgba(var(--positive-rgb), 0.1);
    }
  }

  // negative
  &.negative {
    .status-text {
      color: $negative;
      background-color: rgba(var(--negative-rgb), 0.05);
      border: 1px solid rgba(var(--negative-rgb), 0.1);
    }
  }

  // warning
  &.warning {
    .status-text {
      color: $warning;
      background-color: rgba(var(--warning-rgb), 0.05);
      border: 1px solid rgba(var(--warning-rgb), 0.1);
    }
  }

  // primary
  &.primary {
    .status-text {
      color: $primary;
      background-color: rgba(var(--primary-rgb), 0.05);
      border: 1px solid rgba(var(--primary-rgb), 0.1);
    }
  }
}
</style>
