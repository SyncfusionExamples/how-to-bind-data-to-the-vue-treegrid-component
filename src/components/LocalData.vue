<template>
  <div class="control-pane">
    <div class="control-section">
      <ejs-treegrid
        :dataSource="sampleData"
        :treeColumnIndex="1"
        childMapping="subtasks"
        height="410"
      >
        <e-columns>
          <e-column field="taskID" headerText="Task ID" width="70" textAlign="Right" />
          <e-column field="taskName" headerText="Task Name" width="200" />
          <e-column field="startDate" headerText="Start Date" width="90" format="yMd" textAlign="Right" />
          <e-column field="endDate" headerText="End Date" width="90" format="yMd" textAlign="Right" />
          <e-column field="duration" headerText="Duration" width="80" textAlign="Right" />
          <e-column field="progress" headerText="Progress" width="80" textAlign="Right" />
          <e-column field="priority" headerText="Priority" width="90" />
        </e-columns>
      </ejs-treegrid>
    </div>
  </div>
</template>

<script>
import { TreeGridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-vue-treegrid';
import { sampleData } from '../data';

export default {
  name: 'LocalData',
  components: {
    'ejs-treegrid': TreeGridComponent,
    'e-columns': ColumnsDirective,
    'e-column': ColumnDirective,
  },
  data() {
    return {
      sampleData,
    };
  },
};
</script>
