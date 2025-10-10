<template>
  <v-container fluid>
    <div class="mx-auto">
      <metric-selector-group
        :selected-runs="selectedRuns"
        :selected-run-histories="selectedRunHistories"
        :selected-metric-types="selectedMetricTypes"
        @run-selected="onRunSelected"
        @run-history-selected="onRunHistorySelected"
        @metric-type-selected="onMetricTypeSelected"
      />
      <metric-tree
        :result-metric-data="metricData"
      />
    </div>
  </v-container>
</template>

<script>
import { mapGetters } from "vuex";
import { ccService, handleThriftError } from "@cc-api";
import MetricSelectorGroup from "@/components/Metric/MetricSelectorGroup.vue";
import MetricTree from "@/components/Metric/MetricTree.vue";

export default {
  name: "Metrics",
  components: {
    MetricSelectorGroup,
    MetricTree
  },
  data() {
    return {
      selectedRunId: null,
      selectedRunHistoryId: null,
      selectedRuns: [],
      selectedRunHistories: [],
      selectedMetricTypes: [],
      selectedMetricTypeId: null,
      metricData: {
        runHistoryId: null,
        metricTypeId: null, 
        metrics: [] 
      }
    };
  },
  computed: {
    ...mapGetters("run", [
      "runFilter",
      "runHistoryFilter"
    ])
  },
  async mounted() {
    console.log("Mounted: fetching runs...");
    await this.fetchRun();
  },
  methods: {
    fetchRun() {
      const limit = 5;
      const offset = 0;
      const sortMode = 0;

      return new Promise(resolve => {
        ccService.getClient().getRunData(
          this.runFilter, limit, offset, sortMode,
          handleThriftError(runs => {
            this.selectedRuns = runs.map(r => ({
              id: r.runId.toNumber() ?? 0,
              name: r.name
            }));
            console.log("Runs fetched:", this.selectedRuns);
            resolve(this.selectedRuns);
          })
        );
      });
    },

    fetchRunHistory(runId) {
      const limit = 5;
      const offset = 0;

      return new Promise(resolve => {
        console.log("Fetching run histories for runId:", runId);
        ccService.getClient().getRunHistory(
          [
            runId
          ],
          limit,
          offset,
          this.runHistoryFilter,
          handleThriftError(histories => {
            this.selectedRunHistories = histories.map(h => ({
              id: h.id.toNumber(),
              time: h.time
            }));
            console.log("Run histories fetched:", this.selectedRunHistories);
            resolve(this.selectedRunHistories);
          })
        );
      });
    },

    async fetchMetricData(runHistoryId, metricTypeId) {
      console.log("runHistoryId:",runHistoryId, "metricTypeId:", metricTypeId);
      return new Promise(resolve => {
        ccService.getClient().getMetricResult(
          runHistoryId,
          metricTypeId,
          null,
          handleThriftError(result => {
            console.log("Raw result from API:", result);
            this.metricData = {
              runHistoryId: result.runHistoryId,
              metricTypeId: result.metricTypeId,
              metrics: result.metrics.map(m => ({
                name: m.metricPath,
                value: m.metricValue.toNumber(),
                children: [],
                lazy: true
              }))
            };
            console.log("Metric data fetched:", this.metricData);
            resolve(this.metricData);
          })
        );
      });
    },

    async onRunSelected(runId) {
      console.log("Run selected:", runId);
      this.selectedRunId = runId;
      this.selectedRunHistoryId = null;
      this.selectedMetricTypes = [];
      this.selectedMetricTypeId = null;
      if (runId) {
        const histories = await this.fetchRunHistory(runId);
        console.log("Run histories after selection:", histories);
      }
    },

    onRunHistorySelected(runHistoryId) {
      console.log("Run history selected:", runHistoryId);
      this.selectedRunHistoryId = runHistoryId;
      this.selectedMetricTypes = [];
      this.selectedMetricTypeId = null;

      if (!runHistoryId) return;

      this.selectedMetricTypes = [
        { id: 2, name: "Lines of Code" },
        { id: 3, name: "Effective Lines of Code" },
        { id: 4, name: "Cyclomatic Complexity" }
      ];
      console.log("Metric types initialized:", this.selectedMetricTypes);
    },
    
    async onMetricTypeSelected(metricTypeId) {
      console.log("Metric type selected:", metricTypeId);
      this.selectedMetricTypeId = metricTypeId;
      if (!this.selectedRunHistoryId || !metricTypeId) return;

      try {
        this.metricData = await this.fetchMetricData(
          this.selectedRunHistoryId,
          metricTypeId
        );
        console.log("Metric data after selection:", this.metricData);
      } catch (error) {
        console.error("Failed to fetch metric data", error);
      }
    }
  }
};
</script>