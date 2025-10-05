<template>
  <div v-fill-height>
    <h1>Metrics View</h1>
    <MetricsTreeview />
  </div>
</template>

<script>
import MetricsTreeview from "@/components/Metric/MetricTree.vue";

export default {
  name: "Metrics",
  components: {
    MetricsTreeview
  }
};
</script>
