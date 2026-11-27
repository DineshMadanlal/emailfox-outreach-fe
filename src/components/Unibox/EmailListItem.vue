<template>
  <!-- Email List Item Component -->
  <div
    class="unibox-email-list-item"

    @click="$emit('click', emailJson)"
  >
    <!-- Left Active Selection Bar (for Compact Mode) -->
    <div
      class="active-indicator-bar"
      :class="{
        active: compactView && isActive
      }"
    />

    <!-- Container -->
    <div
      class="unibox-email-list-container"
      :class="{
        'is-active': isActive,
        'is-compact': compactView,
      }"
    >
      <!-- Selection Checkbox (Full-width mode only) -->
      <div class="item-checkbox-wrapper">
        <q-checkbox
          dense
          color="primary"
          class="app-checkbox"
          :disable="isReadOnly"
          :model-value="isSelected"
          @update:model-value="!isReadOnly && $emit('toggle-select', emailJson)"

          @click.stop.prevent
        >
          <AppTooltip
            v-if="isReadOnly"
            content="You have read-only access in this workspace"
          />
        </q-checkbox>
      </div>

      <!-- Star / Important Button (Full-width mode only) -->
      <div
        v-if="canStar &&!compactView"
        class="item-star-wrapper"
      >
        <q-btn
          flat
          round
          dense

          size="sm"
          class="star-action-btn"
          :class="{ 'is-starred': isStarred }"
          :disable="isReadOnly"

          @click.stop.prevent="!isReadOnly && $emit('toggle-star', emailJson)"
        >
          <LocalSvgIcon
            image="star"
            class="star-icon"
          />
          <AppTooltip
            :content="isReadOnly
              ? 'You have read-only access in this workspace'
              : (isStarred ? 'Unstar' : 'Star as important')"
          />
        </q-btn>
      </div>

      <!-- Contact Avatar / Initial Badge -->
      <div
        class="item-avatar-box"
        :style="avatarPaletteStyle"
      >
        <q-img
          v-if="profilePicUrl"
          no-spinner
          :src="profilePicUrl"
          class="avatar-image"
        >
          <template v-slot:error>
            <span class="avatar-initial-text">{{ contactInitial }}</span>
          </template>
        </q-img>

        <span
          v-else
          class="avatar-initial-text"
        >
          {{ contactInitial }}
        </span>
      </div>

      <!-- ========================================================== -->
      <!-- COMPACT CONTENT LAYOUT (compactView)                       -->
      <!-- ========================================================== -->
      <div
        v-if="compactView"
        class="item-compact-content-body ellipsis"
      >
        <!-- Row 1: Name (or Channel Icon + Name if no secondary email) + Time -->
        <div class="compact-header-row">
          <div class="compact-email-wrapper">
            <template v-if="!secondaryEmail">
              <!-- Email -->
              <LocalSvgIcon
                v-if="hasEmailChannel"

                image="mail"
                class="channel-icon"
              />

              <!-- LinkedIn -->
              <LocalSvgIcon
                v-if="hasLinkedinChannel"
                image="linkedin"
                class="channel-icon"
              />
            </template>

            <!-- Primary Name (or email fallback) -->
            <span
              class="contact-name-text ellipsis"
              :class="{ 'text-unread': isUnread }"

              :title="primaryDisplayName"
            >
              {{ primaryDisplayName }}
            </span>
          </div>

          <span class="timestamp-text">
            {{ formattedTimestamp }}
          </span>
        </div>

        <!-- Row 2: Channel Icon + Email (when name and valid email both exist) -->
        <div
          v-if="secondaryEmail"
          class="compact-email-subrow"
        >
          <LocalSvgIcon
            v-if="hasEmailChannel"
            image="mail"
            class="channel-icon"
          />

          <LocalSvgIcon
            v-if="hasLinkedinChannel"
            image="linkedin"
            class="channel-icon"
          />

          <span
            class="contact-email-subtext ellipsis"
            :title="secondaryEmail"
          >
            {{ secondaryEmail }}
          </span>
        </div>

        <!-- Row 3: Message Preview with unread dot -->
        <div class="subject-snippet-line flex items-center no-wrap">
          <span
            v-if="isUnread"
            class="unread-blue-dot"
          />
          <p
            class="subject-snippet-text ellipsis"
            :class="{ 'text-unread': isUnread }"

            :title="messagePreview"
          >
            {{ messagePreview }}
          </p>
        </div>

        <!-- Row 3: Badges (Category + Campaign) -->
        <div
          v-if="replyCategoryName || emailJson.seq_id"
          class="compact-badges-row"
        >
          <!-- Category pill -->
          <ReplyCategoryPill
            v-if="emailJson.reply_category_id"
            :categoryId="emailJson.reply_category_id"
            :isAiCategorised="isAiCategorized"
            :confidence="aiConfidence"
          />

          <!-- Campaign pill -->
          <CampaignPill
            :seqId="emailJson.seq_id"

            v-if="emailJson.seq_id"
          />
        </div>
      </div>

      <!-- ========================================================== -->
      <!-- FULL-WIDTH CONTENT LAYOUT (!compactView)                   -->
      <!-- ========================================================== -->
      <div
        v-else
        class="item-full-content-body"
      >
        <div class="full-content-row">
          <!-- Left details: Contact Email & Latest Message Preview -->
          <div class="sender-subject-column">
            <!-- Line 1: Channel Icon(s) + Contact Email -->
            <div class="contact-header-line">
              <!-- Email channel icon -->
              <LocalSvgIcon
                v-if="hasEmailChannel"

                image="mail"
                class="channel-icon"
              />

              <!-- LinkedIn channel icon -->
              <LocalSvgIcon
                v-if="hasLinkedinChannel"

                image="linkedin"
                class="channel-icon"
              />

              <!-- Primary Name (or email fallback) -->
              <span
                class="contact-name-text ellipsis"
                :class="{ 'text-unread': isUnread }"
                :title="primaryDisplayName"
              >
                {{ primaryDisplayName }}
              </span>

              <!-- Secondary Email (when name exists and email is not example.com) -->
              <span
                v-if="secondaryEmail"
                class="contact-email-subtext ellipsis"
                :title="secondaryEmail"
              >
                {{ secondaryEmail }}
              </span>
            </div>

            <!-- Line 2: Blue dot (if unread) + Latest Message Preview -->
            <div class="subject-snippet-line">
              <span
                v-if="isUnread"
                class="unread-blue-dot"
              />

              <div
                class="subject-snippet-text ellipsis"
                :class="{ 'text-unread': isUnread }"

                :title="messagePreview"
              >
                {{ messagePreview }}
              </div>

            </div>
          </div>

          <!-- Right metadata: AI Pill + Reply Category + Campaign + Time -->
          <div class="item-metadata-pills-row">
            <!-- Reply Category Pill (With AI stars if auto-categorised) -->
            <ReplyCategoryPill
              v-if="emailJson.reply_category_id"

              :confidence="aiConfidence"
              :isAiCategorised="isAiCategorized"
              :categoryId="emailJson.reply_category_id"
            />

            <!-- Campaign Badge -->
            <CampaignPill
              :seqId="emailJson.seq_id"

              v-if="emailJson.seq_id"
            />

            <!-- Timestamp -->
            <span class="timestamp-text">
              {{ formattedTimestamp }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// vue
import { defineComponent, computed } from 'vue';

// components
import AppTooltip from 'components/General/AppTooltip.vue';
import CampaignPill from 'components/Unibox/Components/CampaignPill.vue';
import ReplyCategoryPill from 'components/Unibox/Components/ReplyCategoryPill.vue';

// utils
import { formateDateInAgo } from 'src/utils/dates';
import { getGravatarUrl } from 'src/utils/skyboxApi';

// stores
import { useUniboxStore } from 'src/stores/unibox';

// composables
import { usePermissions } from 'src/composables/usePermissions';

// Brand Colors
import { getBrandColorByName } from 'src/utils/quasarHelpers';

// constants
import { REPLY_SENTIMENT } from 'boot/campaign-constants';
import { UNIBOX_CHANNEL_TYPE, AVATAR_COLOR_PALETTES } from 'boot/unibox-constants';

export default defineComponent({
  name: 'UniboxEmailListItem',

  components: {
    AppTooltip,
    CampaignPill,
    ReplyCategoryPill,
  },

  emits: ['click', 'toggle-star', 'toggle-select'],

  props: {
    emailJson: {
      type: Object,
      required: true,
      default: () => ({}),
    },
    compactView: {
      type: Boolean,
      default: false,
    },
    isActive: {
      type: Boolean,
      default: false,
    },
    isSelected: {
      type: Boolean,
      default: false,
    },
    threadTypeConfig: {
      type: Object,
      default: () => ({}),
    },
  },

  setup(props) {
    // composables
    const { isReadOnly } = usePermissions();

    // store
    const uniboxPinia = useUniboxStore();

    // Unread state
    const isUnread = computed(() => {
      const e = props.emailJson;

      return !e.is_read;
    });

    // Starred / Important state
    const isStarred = computed(() => !!props.emailJson.is_important);

    // AI Categorized state
    const isAiCategorized = computed(() => {
      const e = props.emailJson;
      return Boolean(
        e.is_ai_auto_categorised,
      );
    });

    const aiTooltip = computed(() => {
      const result = props.emailJson?.ai_auto_categorised_result;

      if (result?.confidence) {
        const percent = Math.round(result.confidence * 100);
        return `Categorised automatically by AI (${percent}% confidence)`;
      }

      return 'Categorised automatically by AI';
    });

    const aiConfidence = computed(() => {
      const result = props.emailJson?.ai_auto_categorised_result;
      return typeof result?.confidence === 'number' ? result.confidence : null;
    });

    // Full name from first_name & last_name
    const contactName = computed(() => {
      const e = props.emailJson;
      const first = e.first_name ? e.first_name.trim() : '';
      const last = e.last_name ? e.last_name.trim() : '';
      return `${first} ${last}`.trim();
    });

    // Raw contact email
    const rawEmail = computed(() => {
      const e = props.emailJson;
      return e.contact_email || e.sender || '';
    });

    const isPlaceholderEmail = computed(() => /example\.com/i.test(rawEmail.value));

    // Primary display: Full name if present, else email fallback (even if example.com)
    const primaryDisplayName = computed(() => {
      if (contactName.value) {
        return contactName.value;
      }
      return rawEmail.value || 'Unknown';
    });

    // Secondary email: Only shown if name exists and email does not include example.com
    const secondaryEmail = computed(() => {
      if (contactName.value && rawEmail.value && !isPlaceholderEmail.value) {
        return rawEmail.value;
      }
      return '';
    });

    // Contact initial letter (Derived from primaryDisplayName)
    const contactInitial = computed(() => {
      const str = primaryDisplayName.value.trim();
      return str ? str.charAt(0).toUpperCase() : 'U';
    });

    // Deterministic avatar style palette based on primary identifier
    const avatarPaletteStyle = computed(() => {
      const str = rawEmail.value || primaryDisplayName.value || 'A';
      let charCodeSum = 0;
      for (let i = 0; i < str.length; i += 1) {
        charCodeSum += str.charCodeAt(i);
      }
      const palette = AVATAR_COLOR_PALETTES[charCodeSum % AVATAR_COLOR_PALETTES.length];
      return {
        backgroundColor: palette.bg,
        color: palette.color,
      };
    });

    // Profile picture URL (Gravatar fallback, skipped for example.com)
    const profilePicUrl = computed(() => {
      if (rawEmail.value && !isPlaceholderEmail.value) {
        return getGravatarUrl(rawEmail.value);
      }
      return null;
    });

    // Channel types
    const hasEmailChannel = computed(() => {
      const e = props.emailJson;
      if (e.channels && Array.isArray(e.channels)) {
        return e.channels.includes(UNIBOX_CHANNEL_TYPE.EMAIL);
      }

      // Email Channel
      return e.channel === UNIBOX_CHANNEL_TYPE.EMAIL
      || e.channel === UNIBOX_CHANNEL_TYPE.MULTI_CHANNEL;
    });

    const hasLinkedinChannel = computed(() => {
      const e = props.emailJson;
      if (e.channels && Array.isArray(e.channels)) {
        return e.channels.includes(UNIBOX_CHANNEL_TYPE.LINKEDIN);
      }

      // has linkedin channel
      return (
        e.channel === UNIBOX_CHANNEL_TYPE.LINKEDIN
        || e.channel === UNIBOX_CHANNEL_TYPE.MULTI_CHANNEL
      );
    });

    // Latest Message Preview (preferred over subject)
    const messagePreview = computed(() => {
      const e = props.emailJson;
      return e.latest_message_preview
        || e.latest_subject;
    });

    // Reply Category mapped by reply_category_id from store
    const replyCategory = computed(() => {
      //
      const categoryId = props.emailJson.reply_category_id;

      if (!categoryId) return null;
      return uniboxPinia.getReplyCategoriesList.find(
        (cat) => cat.id === categoryId,
      ) || null;
    });

    const replyCategoryName = computed(() => {
      if (replyCategory.value) {
        return replyCategory.value.name || '';
      }

      return '';
    });

    // Dot color for reply category
    const replyCategoryDotColor = computed(() => {
      if (replyCategory.value?.sentiment === REPLY_SENTIMENT.Positive.value) {
        return getBrandColorByName('positive');
      }
      if (replyCategory.value?.sentiment === REPLY_SENTIMENT.Neutral.value) {
        return getBrandColorByName('warning');
      }
      if (replyCategory.value?.sentiment === REPLY_SENTIMENT.Negative.value) {
        return getBrandColorByName('negative');
      }

      return getBrandColorByName('primary');
    });

    // Formatted timestamp
    const formattedTimestamp = computed(() => {
      const e = props.emailJson;
      const rawDate = e.latest_time;
      if (!rawDate) return '';

      return formateDateInAgo(rawDate);
    });

    // computed
    const canStar = computed(() => !props.threadTypeConfig?.data?.hideStarInListItem);

    return {
      // computed
      canStar,
      isUnread,
      isStarred,
      isReadOnly,
      primaryDisplayName,
      secondaryEmail,
      contactInitial,
      profilePicUrl,
      messagePreview,
      hasEmailChannel,
      isAiCategorized,
      aiConfidence,
      aiTooltip,
      replyCategoryName,
      avatarPaletteStyle,
      formattedTimestamp,
      hasLinkedinChannel,
      replyCategoryDotColor,
    };
  },
});
</script>

<style lang="scss" scoped>
.unibox-email-list-item {
  width: 100%;
  max-width: 100%;
  padding: 4px;

  position: relative;
  background-color: $white;
  border-bottom: 1px solid $grey-50;
  transition: background-color 0.15s ease;

  display: flex;

  cursor: pointer;
  align-items: center;

  // sm max
  @media (max-width: $breakpoint-sm-max) {
    .item-checkbox-wrapper,
    .item-star-wrapper {
      margin-right: 2px;
    }

    .item-avatar-box {
      margin-right: 10px;
    }
  }

  // Active indicator bar
  .active-indicator-bar {
    display: none;
    width: 4px;
    height: 52px;
    background-color: $primary;
    border-radius: 0 8px 8px 0;

    position: absolute;
    left: 4px;

    transition: display 0.15s ease;

    &.active {
      display: unset;
    }
  }

  .unibox-email-list-container {
    width: 100%;
    display: flex;
    border-radius: 6px;
    padding: 8px 12px;

    //
    &.is-active {
      background-color: rgba($color: var(--primary-rgb), $alpha: 0.1);
    }

    //
    &:hover {
      background-color: rgba($color: var(--primary-rgb), $alpha: 0.05);
    }

    // Compact mode layout overrides
    &.is-compact {
      min-height: 90px;
      align-items: flex-start;

      .item-avatar-box {
        margin-right: 10px;
        margin-top: 2px;
      }

      .item-compact-content-body {
        width: 100%;
      }

      .compact-header-row {
        width: 100%;
        margin-bottom: 2px;
        min-width: 0;

        display: flex;
        align-items: center;
        justify-content: space-between;
      }

      .compact-email-wrapper {
        min-width: 0;
        display: flex;
        align-items: center;

        gap: 6px;
      }

      .contact-name-text {
        font-size: 13px;
        font-weight: 500;
        color: $grey;

        max-width: 175px;
        &.text-unread {
          color: $primary;
        }
      }

      .compact-email-subrow {
        display: flex;
        align-items: center;
        gap: 6px;
        margin-top: 2px;
        margin-bottom: 2px;
        min-width: 0;

        .channel-icon {
          width: 14px;
          height: 14px;
          flex-shrink: 0;
        }

        .contact-email-subtext {
          font-size: 12px;
          font-weight: 400;
          color: $grey;
          line-height: 16px;
        }
      }

      .subject-snippet-line {
        margin-top: 3px;
        gap: 6px;
        min-width: 0;

        .unread-blue-dot {
          width: 6px;
          height: 6px;
          min-width: 6px;
          min-height: 6px;
          border-radius: 50%;
          background-color: $primary;
          flex-shrink: 0;
        }

        .subject-snippet-text {
          font-size: 12px;
          line-height: 16px;
          width: 270px;

          &.text-unread {
            color: $black;
            font-weight: 500;
          }
        }
      }

      .compact-badges-row {
        gap: 8px;
        margin-top: 12px;
        flex-wrap: wrap;
        display: flex;
        align-items: center;

        :deep(.unibox-campaign-pill) {
          .campaign-text {
            max-width: 120px;
            font-size: 11px;
          }
        }
      }
    }

    // Full content body (visible when not in compact view)
    .item-full-content-body {
      width: 100%;

      .full-content-row {
        width: 100%;
        gap: 12px;

        display: flex;
        align-items: center;
        justify-content: space-between;

        .sender-subject-column {
          overflow: hidden;

          .contact-header-line {
            display: flex;
            gap: 6px;
            align-items: center;

            .contact-name-text {
              font-size: 14px;
              font-weight: 500;
              color: $grey;

              &.text-unread {
                color: $primary;
              }
            }

            .contact-email-subtext {
              font-size: 13px;
              font-weight: 400;
              color: $grey;
              max-width: 260px;
            }
          }
        }

        .subject-snippet-line {
          margin-top: 4px;
          gap: 6px;
          display: flex;
          flex-wrap: nowrap;
          align-items: center;

          .unread-blue-dot {
            width: 6px;
            height: 6px;
            min-width: 6px;
            min-height: 6px;
            border-radius: 50%;
            background-color: $primary;
            flex-shrink: 0;
          }

          .subject-snippet-text {
            font-size: 13px;
            color: $grey;
            width: 600px;

            &.text-unread {
              color: $black;
              font-weight: 500;
            }
          }
        }

        .item-metadata-pills-row {
          flex-shrink: 0;
          display: flex;
          align-items: center;
          gap: 8px;

          .timestamp-text {
            margin-left: auto;
            font-size: 13px;
            color: $grey;
          }

          @media (max-width: $breakpoint-md-max) {
            width: 100%;
            flex-wrap: wrap;
            gap: 6px;
            margin-top: 2px;
          }
        }

        @media (max-width: $breakpoint-md-max) {
          flex-direction: column;
          align-items: flex-start;
          gap: 6px;
        }
      }
    }
  }

  // checkbox
  .item-checkbox-wrapper {
    margin-right: 4px;
    flex-shrink: 0;

    position: relative;
    top: 2px;
  }

  // star important
  .item-star-wrapper {
    margin-right: 4px;
    flex-shrink: 0;

    .star-action-btn {
      :deep(.star-icon) {
        width: 16px;
        height: 16px;
        @include svg-icon-stroke('path, circle, rect', $grey-200);
      }

      &.is-starred {
        :deep(.star-icon) {
          @include svg-icon-fill('path', #F59E0B);
          @include svg-icon-stroke('path, circle, rect', #F59E0B);
        }
      }
    }
  }

  // avatar
  .item-avatar-box {
    width: 32px;
    height: 32px;
    min-width: 32px;
    min-height: 32px;

    border-radius: 6px;
    margin-right: 14px;
    flex-shrink: 0;

    display: flex;
    align-items: center;
    justify-content: center;

    :deep(.q-img__content) {
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .avatar-image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 6px;
    }

    .avatar-initial-text {
      font-size: 14px;
    }
  }

  :deep(.unibox-campaign-pill) {
    .campaign-text {
      max-width: 160px;
      font-size: 11px;
    }
  }

  .timestamp-text {
    font-size: 13px;
    margin-left: 8px;
    white-space: nowrap;
    color: $grey;
  }
}
</style>
