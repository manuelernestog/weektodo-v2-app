<template>
  <div class="deprecation-banner" role="alert">
    <div class="deprecation-banner-content">
      <i class="bi-exclamation-triangle-fill deprecation-icon" aria-hidden="true"></i>
      <span class="deprecation-text">{{ $t("deprecation.message") }}</span>
    </div>
    <div class="deprecation-actions">
      <button type="button" class="deprecation-btn deprecation-btn-secondary" @click="exportData">
        <i class="bi-cloud-arrow-down" aria-hidden="true"></i>
        <span>{{ $t("deprecation.exportBtn") }}</span>
      </button>
      <button type="button" class="deprecation-btn deprecation-btn-primary" @click="downloadV3">
        <span>{{ $t("deprecation.downloadBtn") }}</span>
        <i class="bi-box-arrow-up-right" aria-hidden="true"></i>
      </button>
    </div>
  </div>
</template>

<script>
import { Modal } from "bootstrap";
import isElectron from "is-electron";
import exportTool from "../helpers/exportTool";

export default {
  name: "deprecationBanner",
  methods: {
    exportData() {
      const exportingModalEl = document.getElementById("exportingModal");
      if (exportingModalEl) {
        const exportingModal = Modal.getOrCreateInstance(exportingModalEl, { backdrop: "static" });
        exportingModal.show();
      }
      exportTool.export();
    },
    downloadV3() {
      if (isElectron()) {
        require("electron").shell.openExternal("https://weektodo.me");
      } else {
        window.open("https://weektodo.me", "_blank", "noopener,noreferrer");
      }
    },
  },
};
</script>

<style scoped lang="scss">
.deprecation-banner {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 8px 16px;
  width: 100%;
  flex-shrink: 0;
  padding: 7px 16px;
  font-size: 0.82rem;
  line-height: 1.35;
  background-color: #fff3cd;
  color: #5c3d00;
  border-bottom: 1px solid #f0d58c;
  z-index: 1000;
}

.deprecation-banner-content {
  display: flex;
  align-items: center;
  gap: 8px;
  text-align: center;
}

.deprecation-icon {
  color: #b7791f;
  font-size: 0.9rem;
  flex-shrink: 0;
}

.deprecation-text {
  font-weight: 500;
}

.deprecation-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.deprecation-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  font-size: 0.78rem;
  font-weight: 600;
  border-radius: 5px;
  border: 1px solid transparent;
  cursor: pointer;
  white-space: nowrap;
  transition: background-color 0.2s ease, border-color 0.2s ease;
}

.deprecation-btn-secondary {
  background-color: rgba(92, 61, 0, 0.08);
  border-color: rgba(92, 61, 0, 0.28);
  color: #5c3d00;

  &:hover {
    background-color: rgba(92, 61, 0, 0.16);
  }
}

.deprecation-btn-primary {
  background-color: #9c6200;
  color: #ffffff;

  &:hover {
    background-color: #7d4e00;
  }
}

.dark-theme {
  .deprecation-banner {
    background-color: #2c2208;
    color: #f3d27a;
    border-bottom-color: #5c4308;
  }

  .deprecation-icon {
    color: #f0b429;
  }

  .deprecation-btn-secondary {
    background-color: rgba(243, 210, 122, 0.1);
    border-color: rgba(243, 210, 122, 0.3);
    color: #f3d27a;

    &:hover {
      background-color: rgba(243, 210, 122, 0.2);
    }
  }

  .deprecation-btn-primary {
    background-color: #b7791f;
    color: #13171d;

    &:hover {
      background-color: #d69e2e;
    }
  }
}
</style>
