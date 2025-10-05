<template>

</template>

<script>
import { ccService } from "@/services/api";
import {
  API_Metric,
  MetricData
} from "@cc/report-server-types";

export default {
  name: "ComponentMetric",

  data(){
    
  },

  methods: {
    async fetchMetric() {
      return await new Promise(resolve => {
        ccService.getClient().getMetricResult(

        )
      });
    }
  }
};
</script>