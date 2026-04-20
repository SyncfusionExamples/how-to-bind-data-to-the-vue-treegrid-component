<template>
  <div id="app">
    <h2>Vue TreeGrid - Data Binding</h2>
    <div class="button-group">
      <button
        :class="['btn', activeView === 'local' ? 'btn-active' : '']"
        @click="activeView = 'local'"
      >
        Local Data
      </button>
      <button
        :class="['btn', activeView === 'remote' ? 'btn-active' : '']"
        @click="activeView = 'remote'"
      >
        Remote Data
      </button>
    </div>

    <LocalData v-if="activeView === 'local'" />
    <RemoteData v-if="activeView === 'remote'" />
  </div>
</template>

<script>
import LocalData from './components/LocalData.vue';
import RemoteData from './components/RemoteData.vue';

export default {
  name: 'App',
  components: {
    LocalData,
    RemoteData,
  },
  data() {
    return {
      activeView: 'local',
    };
  },
};
</script>

<style>
@import '../node_modules/@syncfusion/ej2-base/styles/material.css';
@import '../node_modules/@syncfusion/ej2-buttons/styles/material.css';
@import '../node_modules/@syncfusion/ej2-grids/styles/material.css';
@import '../node_modules/@syncfusion/ej2-treegrid/styles/material.css';
@import '../node_modules/@syncfusion/ej2-navigations/styles/material.css';
@import '../node_modules/@syncfusion/ej2-dropdowns/styles/material.css';
@import '../node_modules/@syncfusion/ej2-inputs/styles/material.css';
@import '../node_modules/@syncfusion/ej2-popups/styles/material.css';

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #f5f6fa;
}

#app {
  max-width: 1100px;
  margin: 30px auto;
  padding: 0 16px;
}

h2 {
  font-size: 1.6rem;
  color: #333;
  margin-bottom: 20px;
}

.button-group {
  display: flex;
  gap: 12px;
  margin-bottom: 24px;
}

.btn {
  padding: 10px 28px;
  font-size: 14px;
  font-weight: 600;
  border: 2px solid #1565c0;
  border-radius: 4px;
  cursor: pointer;
  background: #fff;
  color: #1565c0;
  transition: background 0.2s, color 0.2s;
}

.btn:hover {
  background: #e3f0ff;
}

.btn-active {
  background: #1565c0;
  color: #fff;
}

.control-pane {
  background: #fff;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  padding: 20px;
}
</style>
