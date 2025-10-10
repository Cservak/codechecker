<template>
  <v-card>
    <v-treeview
      v-model="tree"
      :open="initiallyOpen"
      :items="items"
      activatable
      item-key="name"
      open-on-click
      :load-children="loadChildren"
    >
      <template v-slot:prepend="{ item, open }">
        <v-icon>
          {{
            item.lazy
              ? (open ? 'mdi-folder-open' : 'mdi-folder')
              : 'mdi-file'
          }}
        </v-icon>
      </template>

      <template v-slot:label="{ item }">
        <span>{{ item.name }}</span>
        <span v-if="item.value != null">{{ item.value }}</span>
      </template>
    </v-treeview>
  </v-card>
</template>

<script>
import { ccService, handleThriftError } from "@cc-api";

export default {
  name: "MetricTree",
  props: {
    resultMetricData: { type: Object, default: () => {} }
  },
  data() {
    return {
      tree: [],
      items: [],
      initiallyOpen: []
    };
  },
  watch: {
    resultMetricData: {
      immediate: true,
      handler(newData) {
        if (!newData || !newData.metrics) return;
        this.items = newData.metrics.map(m => {
          const isFile = /\.[a-z0-9]+$/i.test(m.metricPath);
          return {
            name: m.metricPath,
            value: m.metricValue.toNumber() ?? 0,
            lazy: !isFile
          };
        });
        console.log("Root items set:", this.items);
        this.initiallyOpen = this.items
          .filter(i => i.lazy)
          .map(i => i.name);
      }
    }
  },
  methods: {
    loadChildren(item) {
      return new Promise(resolve => {
        ccService.getClient().getMetricResult(
          this.resultMetricData.runHistoryId,
          this.resultMetricData.metricTypeId,
          item.name,
          handleThriftError(result => {
            const children = result.metrics.map(m => {
              const isFile = /\.[a-z0-9]+$/i.test(m.metricPath);
              return {
                name: m.metricPath,
                value: m.metricValue.toNumber() ?? 0,
                lazy: !isFile 
              };
            });
            console.log("Children resolved for", item.name, ":", children);
            resolve(children);
          })
        );
      });
    }
  }
};
</script>
