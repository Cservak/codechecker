<template>
  <v-row>
    <v-col cols="12" sm="4">
      <v-select
        v-model="selectedRunId"
        :items="selectedRuns"
        item-text="name"
        item-value="id"
        label="Please select run"
        solo
        @change="onRunChange"
      />
    </v-col>

    <v-col cols="12" sm="4">
      <v-select
        v-model="selectedRunHistoryId"
        :items="selectedRunHistories"
        item-text="time"
        item-value="id"
        label="Please select run history"
        solo
        :disabled="!selectedRunId"
        @change="onRunHistoryChange"
      />
    </v-col>

    <v-col cols="12" sm="4">
      <v-select
        v-model="selectedMetricTypeId"
        :items="selectedMetricTypes"
        item-text="name"
        item-value="id"
        label="Please select metric type"
        solo
        :disabled="!selectedRunHistoryId"
        @change="onMetricTypeChange"
      />
    </v-col>
  </v-row>
</template>

<script>
export default {
  name: "MetricSelectorGroup",
  props: {
    selectedRuns: {
      type: Array,
      default: () => []
    },
    selectedRunHistories: {
      type: Array,
      default: () => []
    },
    selectedMetricTypes: {
      type: Array,
      default: () => []
    }
  },
  data() {
    return {
      selectedRunId: null,
      selectedRunHistoryId: null,
      selectedMetricTypeId: null
    };
  },
  methods: {
    onRunChange(runId) {
      this.selectedRunHistoryId = null;
      this.selectedMetricTypeId = null;
      this.$emit("run-selected", runId);
    },

    onRunHistoryChange(runHistoryId) {
      this.selectedMetricTypeId = null;
      this.$emit("run-history-selected", runHistoryId);
    },

    onMetricTypeChange(metricTypeId) {
      this.$emit("metric-type-selected", metricTypeId);
    }
  }
};
</script>