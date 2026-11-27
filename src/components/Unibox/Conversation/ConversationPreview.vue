<template>
  <div
    class="unibox-conversation-preview custom-scrollbar"
  >
    <q-intersection
      @visibility="onVisibilityChange"
    />

    <!-- Top Action Toolbar -->
    <Toolbar
      v-if="shouldShowToolbar"
      :hasPrev="hasPrevThread"
      :hasNext="hasNextThread"
      :threadJson="threadJson"
      :fetchedData="fetchedData"
      :hideToolbarForContactView="hideToolbarForContactView"
      :threadTypeConfig="threadTypeConfig"

      :class="{ 'page-scrolled': isPageScrolled }"

      @toggle-star="onToggleStar"
      @toggle-read="onMarkUnread"
      @view-activities="onViewActivities"

      @close="$emit('close')"
      @prev-thread="$emit('prev-thread')"
      @next-thread="$emit('next-thread')"
      @update:reply-category="handleReplyCategoryUpdate"
    />

    <!-- Main Container -->
    <div
      ref="scrollContainerRef"
      class="conversation-scroll-container"
    >
      <!-- Loading State -->
      <div
        v-if="isLoading || isFetchingMessages"
        class="loading-container"
      >
        <ApiLoader
          show
        />
      </div>

      <div
        v-else
        class="conversation-content-wrapper"
        :class="{ 'is-empty': conversationMessages.length === 0 }"
      >
        <!-- Empty Messages Placeholder -->
        <div
          v-if="conversationMessages.length === 0"
          class="empty-conversation-state"
        >
          <div class="empty-icon-circle">
            <LocalSvgIcon
              image="sequence"
              class="empty-icon"
            />
          </div>
          <p class="conversation-empty-title">
            Outreach hasn't started yet
          </p>
          <p class="conversation-empty-description">
            Messages will appear here once the campaign begins sending to this contact.
          </p>
        </div>

        <template
          v-for="(message, index) in conversationMessages"
          :key="`conversation-preview-${index}-${message.id || message.message_id || ''}`"
        >
          <!-- Email Message Branch -->
          <template v-if="isEmailMessage(message)">
            <EmailMessageCard
              :messageJson="message"
              :contactData="fetchedData"
              :threadTypeConfig="threadTypeConfig"
              :defaultExpanded="index === conversationMessages.length - 1"

              @reply="handleEmailReply"
              @forward="handleEmailForward"
            />
          </template>

          <!-- LinkedIn Message Branch -->
          <template v-else-if="isLinkedInMessage(message)">
            <LinkedInMessageCard
              :messageJson="message"
              :contactData="fetchedData"
              :defaultExpanded="index === conversationMessages.length - 1"
              @reply="handleLinkedInReply"
            />
          </template>
        </template>
      </div>
    </div>
    <!-- Reply Editor Modal Dialog -->
    <q-dialog
      v-model="modals.showReplyEditor"
      :maximized="modals.replyEditorType.maximized"
      :persistent="modals.replyEditorType.persistent"
      :position="modals.replyEditorType.maximized ? 'standard' : 'bottom'"
      :class="{ 'app-bottom-dialog': !modals.replyEditorType.maximized }"
    >
      <ReplyEditor
        :maximized="modals.replyEditorType.maximized"
        :messageJson="activeReplyMessage"
        :threadJson="threadJson"
        :contactData="fetchedData"
        @onMaximize="handleReplyEditorResize"
        @onSuccessReply="onSuccessReply"
        @updatePersistentStatus="handleReplyEditorPersistentStatus"
      />
    </q-dialog>

    <!-- Forward Editor Modal Dialog -->
    <q-dialog
      v-model="modals.showForwardEditor"
      :maximized="modals.forwardEditorType.maximized"
      :persistent="modals.forwardEditorType.persistent"
      :position="modals.forwardEditorType.maximized ? 'standard' : 'bottom'"
      :class="{ 'app-bottom-dialog': !modals.forwardEditorType.maximized }"
    >
      <ForwardEditor
        :maximized="modals.forwardEditorType.maximized"
        :messageJson="activeForwardMessage"
        :threadJson="threadJson"
        :contactData="fetchedData"
        @onMaximize="handleForwardEditorResize"
        @onSuccessForward="onSuccessForward"
        @updatePersistentStatus="handleForwardEditorPersistentStatus"
      />
    </q-dialog>

    <!-- LinkedIn Reply Editor Modal Dialog -->
    <q-dialog
      v-model="modals.showLinkedInReplyEditor"

      :position="isMobileDevice ? 'standard' : 'right'"
      :transition-show="isMobileDevice ? 'slide-up' : ''"
      :transition-hide="isMobileDevice ? 'slide-down' : ''"
      :persistent="modals.linkedInReplyEditorType.persistent"
      :class="isMobileDevice
        ? 'app-modal-dialog' : 'app-modal-dialog--right-positioned'"
    >
      <LinkedInReplyEditor
        :threadJson="threadJson"
        :contactData="fetchedData"
        :messageJson="activeLinkedInReplyMessage"

        @onSuccessReply="onSuccessLinkedInReply"
        @updatePersistentStatus="handleLinkedInReplyEditorPersistentStatus"
      />
    </q-dialog>
  </div>
</template>

<script>
// vue
import {
  defineComponent, reactive, toRefs, computed, watch, onMounted,
  defineAsyncComponent, ref, nextTick,
} from 'vue';

// components
import ApiLoader from 'components/General/ApiLoader.vue';
import Toolbar from 'components/Unibox/Conversation/Toolbar.vue';
import EmailMessageCard from 'components/Unibox/Conversation/MessageCards/EmailMessageCard.vue';
import LinkedInMessageCard from
  'components/Unibox/Conversation/MessageCards/LinkedInMessageCard.vue';

// utils
import {
  fetchUniboxConversationMessages,
  fetchUniboxUntrackedParsedMessage,
} from 'src/utils/unibox';

// Composables
import useAppHelpersApi from 'src/composables/app-helpers.js';

// constants
import { UNIBOX_CHANNEL_TYPE } from 'boot/unibox-constants';

export default defineComponent({
  name: 'UniboxConversationPreview',

  components: {
    Toolbar,
    ApiLoader,
    EmailMessageCard,
    LinkedInMessageCard,
    ReplyEditor: defineAsyncComponent(
      () => import('components/Unibox/Modals/ReplyEditor.vue'),
    ),
    ForwardEditor: defineAsyncComponent(
      () => import('components/Unibox/Modals/ForwardEditor.vue'),
    ),
    LinkedInReplyEditor: defineAsyncComponent(
      () => import('components/Unibox/Modals/LinkedInReplyEditor.vue'),
    ),
  },

  emits: [
    'close',
    'prev-thread',
    'next-thread',
    'update-category',
    'toggle-star',
    'toggle-read',
    'update:replyCategory',
  ],

  props: {
    threadJson: {
      type: Object,
      default: () => ({}),
    },
    isLoading: {
      type: Boolean,
      default: false,
    },
    hasPrevThread: {
      type: Boolean,
      default: false,
    },
    hasNextThread: {
      type: Boolean,
      default: false,
    },
    threadTypeConfig: {
      type: Object,
      default: () => ({}),
    },
    hideToolbar: {
      type: Boolean,
      default: false,
    },
    hideToolbarForContactView: {
      type: Boolean,
      default: false,
    },
  },

  setup(props, { emit }) {
    //
    const { isMobileDevice } = useAppHelpersApi();

    // state
    const state = reactive({
      fetchedData: null,
      isFetchingMessages: false,
      isPageScrolled: false,

      // Modal dialogs state
      modals: {
        showReplyEditor: false,
        replyEditorType: {
          maximized: false,
          persistent: false,
        },
        showForwardEditor: false,
        forwardEditorType: {
          maximized: false,
          persistent: false,
        },
        showLinkedInReplyEditor: false,
        linkedInReplyEditorType: {
          maximized: false,
          persistent: false,
        },
      },
      activeReplyMessage: null,
      activeForwardMessage: null,
      activeLinkedInReplyMessage: null,
    });

    // refs
    const scrollContainerRef = ref(null);

    // methods
    const scrollToBottom = () => {
      nextTick(() => {
        const applyScroll = () => {
          let el = scrollContainerRef.value;
          for (let i = 0; i < 4 && el && el !== document.body; i += 1) {
            if (el.scrollHeight > el.clientHeight) {
              el.scrollTop = el.scrollHeight;
            }
            el = el.parentElement;
          }
        };

        applyScroll();
        setTimeout(applyScroll, 100);
      });
    };

    // Fetch conversation message history for contact_mapping_id (tracked) or id (untracked)
    const loadMessages = async () => {
      const thread = props.threadJson;

      const rawId = thread?.id;
      const mappingId = thread?.contact_mapping_id;

      // Determine if UUID (contact_mapping_id) or numeric id (untracked)
      const isUUID = !!mappingId || (typeof rawId === 'string' && rawId.includes('-'));
      const targetId = mappingId || rawId;

      if (!targetId) {
        state.fetchedData = null;
        return;
      }

      try {
        state.isFetchingMessages = true;
        if (isUUID) {
          // Tracked campaign conversation
          const response = await fetchUniboxConversationMessages({
            contactMappingId: targetId,
          });

          state.fetchedData = response?.data || response;
        } else {
          // Untracked parsed message
          const response = await fetchUniboxUntrackedParsedMessage({
            id: targetId,
          });

          state.fetchedData = response?.data || response;
        }
      } catch (error) {
        state.fetchedData = null;
      } finally {
        state.isFetchingMessages = false;
        scrollToBottom();
      }
    };

    const onToggleStar = () => {
      emit('toggle-star', props.threadJson);
    };

    const onMarkUnread = () => {
      emit('toggle-read', props.threadJson);
    };

    const onViewActivities = () => {
      // Activities panel toggle
    };

    const handleReplyCategoryUpdate = async (newValue) => {
      if (state.fetchedData) {
        state.fetchedData.reply_category_id = newValue;
        state.fetchedData.is_ai_auto_categorised = false;
        state.fetchedData.ai_auto_categorised_result = null;
      }
      emit('update:replyCategory', newValue);
    };

    const onVisibilityChange = (isVisible) => {
      state.isPageScrolled = !isVisible;
    };

    // Computed messages list from fetchedData
    const conversationMessages = computed(() => {
      if (!state.fetchedData) return [];
      if (Array.isArray(state.fetchedData.messages)) {
        return state.fetchedData.messages;
      }
      // Single message fallback (e.g. untracked parsed reply)
      return [state.fetchedData];
    });

    // Determines if toolbar should be visible
    const shouldShowToolbar = computed(() => {
      if (props.hideToolbar) return false;
      if (props.hideToolbarForContactView) {
        if (props.isLoading || state.isFetchingMessages) {
          return false;
        }
        return conversationMessages.value.length > 0;
      }
      return true;
    });

    // Helper condition checks for message channels
    const isEmailMessage = (message) => (
      !message?.step_type
      || message.step_type === UNIBOX_CHANNEL_TYPE.EMAIL
    );

    const isLinkedInMessage = (message) => !!(
      message?.step_type?.startsWith(UNIBOX_CHANNEL_TYPE.LINKEDIN)
    );

    // Reply trigger: open ReplyEditor with active message context
    const handleEmailReply = (messageJson) => {
      state.activeReplyMessage = messageJson;
      state.modals.showReplyEditor = true;
    };

    // Callback on successful email reply: close modal and reload conversation
    const onSuccessReply = () => {
      state.modals.showReplyEditor = false;
      loadMessages();
    };

    // Toggle full-screen / maximized modal view
    const handleReplyEditorResize = () => {
      const isMax = state.modals.replyEditorType.maximized;
      state.modals.replyEditorType.maximized = !isMax;
    };

    // Keep modal open if user has draft content
    const handleReplyEditorPersistentStatus = (status) => {
      state.modals.replyEditorType.persistent = status;
    };

    // Forward trigger: open ForwardEditor with active message context
    const handleEmailForward = (messageJson) => {
      state.activeForwardMessage = messageJson;
      state.modals.showForwardEditor = true;
    };

    // Callback on successful email forward: close modal and reload conversation
    const onSuccessForward = () => {
      state.modals.showForwardEditor = false;
      loadMessages();
    };

    // Toggle full-screen / maximized modal view for forward editor
    const handleForwardEditorResize = () => {
      const isMax = state.modals.forwardEditorType.maximized;
      state.modals.forwardEditorType.maximized = !isMax;
    };

    // Keep forward modal open if user has draft content
    const handleForwardEditorPersistentStatus = (status) => {
      state.modals.forwardEditorType.persistent = status;
    };

    // LinkedIn Reply trigger: open LinkedInReplyEditor with active message context
    const handleLinkedInReply = (messageJson) => {
      state.activeLinkedInReplyMessage = messageJson;
      state.modals.showLinkedInReplyEditor = true;
    };

    // Callback on successful LinkedIn reply: close modal and reload conversation
    const onSuccessLinkedInReply = () => {
      loadMessages();
    };

    // Keep LinkedIn modal open if user has draft content
    const handleLinkedInReplyEditorPersistentStatus = (status) => {
      state.modals.linkedInReplyEditorType.persistent = status;
    };

    // lifecycle hooks
    watch(() => props.threadJson?.contact_mapping_id || props.threadJson?.id, () => {
      loadMessages();
    });

    onMounted(() => {
      loadMessages();
    });

    return {
      // refs
      scrollContainerRef,

      // state
      ...toRefs(state),

      // computed
      isMobileDevice,
      conversationMessages,
      shouldShowToolbar,

      // methods
      isEmailMessage,
      isLinkedInMessage,
      onToggleStar,
      onMarkUnread,
      onViewActivities,
      onVisibilityChange,
      handleReplyCategoryUpdate,

      handleEmailReply,
      onSuccessReply,
      handleReplyEditorResize,
      handleReplyEditorPersistentStatus,

      handleEmailForward,
      onSuccessForward,
      handleForwardEditorResize,
      handleForwardEditorPersistentStatus,

      handleLinkedInReply,
      onSuccessLinkedInReply,
      handleLinkedInReplyEditorPersistentStatus,
    };
  },
});
</script>

<style lang="scss" scoped>
.unibox-conversation-preview {
  flex: 1;
  display: flex;
  flex-direction: column;

  .conversation-scroll-container {
    overflow-y: auto;
    background-color: #F8FAFC;

    flex: 1;
    display: flex;
    flex-direction: column;

    .loading-container {
      position: relative;
      padding: 60px 16px;
    }

    .conversation-content-wrapper {
      padding: 20px;

      display: flex;
      flex-direction: column;
      gap: 16px;

      &.is-empty {
        flex: 1;
        padding: 40px 20px;

        display: flex;
        flex-direction: column;
        align-items: center;
      }

      .empty-conversation-state {
        display: flex;
        flex-direction: column;
        align-items: center;
        // justify-content: center;
        text-align: center;
        max-width: 440px;

        .empty-icon-circle {
          width: 52px;
          height: 52px;
          border-radius: 50%;
          background-color: rgba(var(--primary-rgb), 0.1);
          display: flex;
          align-items: center;
          justify-content: center;
          margin-bottom: 16px;

          :deep(.empty-icon) {
            width: 22px;
            height: 22px;
            @include svg-icon-stroke('path, circle, rect', $primary);
          }
        }

        .conversation-empty-title {
          font-size: 18px;
          line-height: 26px;
          font-weight: 600;
          color: $black;
          margin: 0 0 6px 0;
        }

        .conversation-empty-description {
          font-size: 14px;
          line-height: 20px;
          color: $grey;
          max-width: 380px;
          margin: 0;
        }
      }
    }
  }
}
</style>
