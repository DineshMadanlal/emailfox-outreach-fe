<template>
  <div class="warmup-identifiers-settings custom-scrollbar">
    <!-- How to Use Right Drawer -->
    <q-dialog
      v-model="modals.showHowToUseDrawer"
      :class="isMobileDevice
        ? 'app-modal-dialog' : 'app-modal-dialog--right-positioned'"
      :position="isMobileDevice ? 'standard' : 'right'"
      :transition-show="isMobileDevice ? 'slide-up' : ''"
      :transition-hide="isMobileDevice ? 'slide-down' : ''"
    >
      <WarmupIdentifiersGuide
        :identifiers="identifiers"
        @copyAll="onCopyAllIdentifiers"
        @closeModal="modals.showHowToUseDrawer = false"
      />
    </q-dialog>

    <!-- Regenerate Confirmation Modal -->
    <q-dialog
      v-model="modals.showRegenerateModal"
      class="app-modal-dialog"
      :transition-show="isMobileDevice ? 'slide-up' : ''"
      :transition-hide="isMobileDevice ? 'slide-down' : ''"
    >
      <q-card
        flat
        class="app-modal-card regenerate-identifiers-modal-card"
      >
        <!-- Header -->
        <div class="app-modal-header">
          <h4 class="modal-header-text">
            Regenerate Warmup Identifiers
          </h4>

          <q-space />

          <q-btn
            flat
            round
            dense
            v-close-popup
            color="negative"
            class="app-negative-button"
          >
            <LocalSvgIcon
              image="close"
              classes="app-negative-icon"
            />
          </q-btn>
        </div>

        <!-- Body -->
        <div class="app-modal-content regenerate-modal-content">
          <p class="regenerate-confirm-text">
            Are you sure you want to regenerate all {{ identifiers.length }} warmup
            {{ identifiers.length === 1 ? 'identifier' : 'identifiers' }}?
          </p>

          <div class="regenerate-warning-box">
            <p class="warning-box-title">
              Please note
            </p>
            <ul class="warning-box-list">
              <li>All existing identifiers will be replaced.</li>
              <li>New warmup emails will use the newly generated identifiers.</li>
              <li>
                Your existing Gmail, Outlook, or other email filters will no longer match the
                new identifiers.
              </li>
              <li>
                You'll need to update your filters to avoid warmup emails appearing in
                your inbox.
              </li>
            </ul>
          </div>
        </div>

        <!-- Footer -->
        <div class="app-modal-footer regenerate-modal-footer">
          <q-btn
            no-caps
            unelevated
            color="primary"
            label="Regenerate Identifiers"
            :loading="loaders.isRegenerating"
            @click="onConfirmRegenerate"
          />

          <q-btn
            flat
            no-caps
            unelevated
            v-close-popup
            color="primary"
            class="light-primary-btn"
            label="Do Nothing"
            :disable="loaders.isRegenerating"
          />
        </div>
      </q-card>
    </q-dialog>

    <!-- Header -->
    <div class="settings-section-header">
      <!-- Left side -->
      <div class="settings-header-left-side">
        <p class="settings-header-text">
          Warmup Identifiers
        </p>

        <p class="settings-label-text">
          Manage identifiers used to recognise and filter warmup emails across your workspace.
          <span
            class="how-to-use-link"
            @click="modals.showHowToUseDrawer = true"
          >
            How to use it?
          </span>
        </p>
      </div>

      <!-- Right side -->
      <div class="settings-header-right-side identifiers-header-actions">
        <!-- Regenerate Identifiers -->
        <div
          class="inline-block"
          :class="{ 'cursor-not-allowed': isReadOnly }"
        >
          <q-btn
            flat
            no-caps
            unelevated
            color="primary"
            class="light-primary-btn h-fit"
            label="Regenerate Identifiers"
            :loading="loaders.isRegenerating"
            :disable="isReadOnly || identifiers.length === 0"
            @click="!isReadOnly && (modals.showRegenerateModal = true)"
          >
            <AppTooltip
              v-if="isReadOnly"
              content="You have read-only access in this workspace"
            />
          </q-btn>
        </div>

        <!-- Copy Identifiers -->
        <q-btn
          no-caps
          unelevated
          color="primary"
          class="h-fit"
          label="Copy Identifiers"
          :disable="identifiers.length === 0"
          @click="onCopyAllIdentifiers"
        />
      </div>
    </div>

    <!-- Content -->
    <div class="settings-section-content">
      <div class="identifiers-content-wrapper">
        <!-- Loader -->
        <ApiLoader
          v-if="loaders.isFetching"
          show
        />

        <!-- Helper Description -->
        <p class="identifiers-helper-text">
          A unique identifier added to warmup emails. Use it to create filters in your email
          provider and automatically archive or delete warmup emails from your inbox.
        </p>

        <!-- Identifiers List Card -->
        <div
          v-if="identifiers.length > 0"
          class="identifiers-list-card"
        >
          <div
            v-for="(identifier, index) in identifiers"
            :key="`warmup-identifier-${index}-${identifier}`"
            class="identifier-row"
          >
            <span class="identifier-value">
              {{ identifier }}
            </span>

            <q-btn
              flat
              round
              dense
              size="sm"
              class="copy-identifier-btn"
              @click="onCopyIdentifier(identifier)"
            >
              <LocalSvgIcon
                image="copy"
                classes="copy-icon"
              />
              <AppTooltip content="Copy identifier" />
            </q-btn>
          </div>
        </div>

        <!-- Empty State -->
        <div
          v-else-if="!loaders.isFetching"
          class="identifiers-empty-state"
        >
          No warmup identifiers found for this workspace.
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// vue
import {
  defineComponent, reactive, toRefs, onMounted, getCurrentInstance, computed,
} from 'vue';

// quasar
import { copyToClipboard, useMeta } from 'quasar';

// composables
import useAppHelpersApi from 'src/composables/app-helpers.js';
import { usePermissions } from 'src/composables/usePermissions';

// components
import ApiLoader from 'components/General/ApiLoader.vue';
import AppTooltip from 'components/General/AppTooltip.vue';
import WarmupIdentifiersGuide from 'components/Warmup/Modals/WarmupIdentifiersGuide.vue';

// utils
import {
  getWarmupIdentifiers,
  regenerateWarmupIdentifiers,
} from 'src/utils/warmupApi';

export default defineComponent({
  name: 'WarmupIdentifiers',

  components: {
    ApiLoader,
    AppTooltip,
    WarmupIdentifiersGuide,
  },

  setup() {
    // instance
    const { appContext } = getCurrentInstance();

    // composables
    const { generateMetadata, isMobileDevice } = useAppHelpersApi();
    const { isReadOnly } = usePermissions();

    // metadata
    useMeta(generateMetadata('Warmup Identifiers'));

    // state
    const state = reactive({
      identifiers: [],
      loaders: {
        isFetching: false,
        isRegenerating: false,
      },
      modals: {
        showRegenerateModal: false,
        showHowToUseDrawer: false,
      },
    });

    // computed
    const filterQueryString = computed(() => state.identifiers.join(' OR '));

    // methods
    const fetchWarmupIdentifiers = async () => {
      try {
        state.loaders.isFetching = true;

        const response = await getWarmupIdentifiers();
        state.identifiers = Array.isArray(response?.warmup_identifiers)
          ? response.warmup_identifiers
          : [];
      } catch (error) {
        if (error?.message?.toLowerCase().includes('not found')) {
          state.identifiers = [];
          return;
        }

        appContext.config.globalProperties.$toast({
          warning: true,
          message: error.message,
        });
      } finally {
        state.loaders.isFetching = false;
      }
    };

    const onCopyIdentifier = async (identifier) => {
      try {
        await copyToClipboard(identifier);
        appContext.config.globalProperties.$toast({
          message: 'Identifier copied to clipboard',
        });
      } catch (error) {
        appContext.config.globalProperties.$toast({
          warning: true,
          message: 'Failed to copy identifier',
        });
      }
    };

    const onCopyAllIdentifiers = async () => {
      if (!filterQueryString.value) return;

      try {
        await copyToClipboard(filterQueryString.value);
        appContext.config.globalProperties.$toast({
          message: 'All identifiers copied to clipboard',
        });
      } catch (error) {
        appContext.config.globalProperties.$toast({
          warning: true,
          message: 'Failed to copy identifiers',
        });
      }
    };

    const onConfirmRegenerate = async () => {
      if (isReadOnly.value) return;

      try {
        state.loaders.isRegenerating = true;

        const response = await regenerateWarmupIdentifiers();
        if (Array.isArray(response?.warmup_identifiers)) {
          state.identifiers = response.warmup_identifiers;
        } else {
          await fetchWarmupIdentifiers();
        }

        state.modals.showRegenerateModal = false;

        appContext.config.globalProperties.$toast({
          message: 'Warmup identifiers regenerated successfully',
        });
      } catch (error) {
        appContext.config.globalProperties.$toast({
          warning: true,
          message: error.message,
        });
      } finally {
        state.loaders.isRegenerating = false;
      }
    };

    // lifecycle
    onMounted(() => {
      fetchWarmupIdentifiers();
    });

    return {
      // state
      ...toRefs(state),

      // computed
      isReadOnly,
      isMobileDevice,
      filterQueryString,

      // methods
      onCopyIdentifier,
      onCopyAllIdentifiers,
      onConfirmRegenerate,
      fetchWarmupIdentifiers,
    };
  },
});
</script>

<style lang="scss" scoped>
.warmup-identifiers-settings {
  width: 100%;
  height: 100%;
  overflow-y: auto;

  .how-to-use-link {
    color: $primary;
    cursor: pointer;
    font-weight: 500;
    margin-left: 4px;

    &:hover {
      text-decoration: underline;
    }
  }

  .identifiers-header-actions {
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: nowrap;
    flex-shrink: 0;
    white-space: nowrap;

    @media (max-width: $breakpoint-xs-max) {
      flex-wrap: wrap;
    }
  }

  .identifiers-content-wrapper {
    position: relative;
    max-width: 560px;

    .identifiers-helper-text {
      color: $grey-700;
      font-size: 13px;
      line-height: 20px;
      margin-bottom: 16px;
    }

    .identifiers-list-card {
      border: 1px solid $grey-50;
      border-radius: 6px;
      background-color: $white;
      overflow: hidden;
      margin-bottom: 24px;

      .identifier-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 12px 16px;
        border-bottom: 1px solid $grey-50;

        &:last-child {
          border-bottom: none;
        }

        .identifier-value {
          color: $black;
          font-size: 13px;
          font-weight: 500;
          letter-spacing: 0.2px;
        }

        .copy-identifier-btn {
          :deep(.copy-icon) {
            width: 16px;
            height: 16px;
            @include svg-icon-stroke('path, rect', $grey);
          }

          &:hover {
            :deep(.copy-icon) {
              @include svg-icon-stroke('path, rect', $primary);
            }
          }
        }
      }
    }

    .identifiers-empty-state {
      padding: 32px 16px;
      text-align: center;
      border: 1px dashed $grey-100;
      border-radius: 6px;
      color: $grey;
      font-size: 14px;
    }
  }
}

.regenerate-identifiers-modal-card {
  width: 100%;
  max-width: 520px;

  .regenerate-modal-content {
    .regenerate-confirm-text {
      color: $grey-800;
      font-size: 14px;
      line-height: 20px;
      margin-bottom: 16px;
    }

    .regenerate-warning-box {
      padding: 14px 16px;
      border-radius: 6px;
      background-color: rgba($color: var(--warning-rgb), $alpha: 0.06);
      border: 1px solid rgba($color: var(--warning-rgb), $alpha: 0.16);

      .warning-box-title {
        color: $warning;
        font-size: 13px;
        font-weight: 600;
        margin-bottom: 8px;
      }

      .warning-box-list {
        margin: 0;
        padding-left: 18px;
        color: $grey-800;
        font-size: 13px;
        line-height: 20px;

        li + li {
          margin-top: 4px;
        }
      }
    }
  }

  .regenerate-modal-footer {
    display: flex;
    align-items: center;
    gap: 12px;
  }
}
</style>
