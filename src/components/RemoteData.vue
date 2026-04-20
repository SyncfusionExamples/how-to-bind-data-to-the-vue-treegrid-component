<template>
  <div class="control-pane">
    <div class="control-section">
      <ejs-treegrid
        :dataSource="data"
        hasChildMapping="isParent"
        height="350"
        :pageSettings="pageSettings"
        :treeColumnIndex="1"
        :allowPaging="true"
        idMapping="TaskID"
        parentIdMapping="parentItem"
      >
        <e-columns>
          <e-column field="TaskID" headerText="Task ID" width="120" textAlign="Right" />
          <e-column field="TaskName" headerText="Task Name" width="200" />
          <e-column field="StartDate" headerText="Start Date" width="110" format="yMd" textAlign="Right" />
          <e-column field="EndDate" headerText="End Date" width="110" format="yMd" textAlign="Right" />
          <e-column field="Progress" headerText="Progress" width="90" />
        </e-columns>
        <template v-slot:inject>
          <e-inject :services="services" />
        </template>
      </ejs-treegrid>
    </div>
  </div>
</template>

<script>
import {
  TreeGridComponent,
  ColumnsDirective,
  ColumnDirective,
  Page,
} from '@syncfusion/ej2-vue-treegrid';
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

export default {
  name: 'RemoteData',
  components: {
    'ejs-treegrid': TreeGridComponent,
    'e-columns': ColumnsDirective,
    'e-column': ColumnDirective,
  },
  data() {
    return {
      data: new DataManager({
        url: 'https://services.syncfusion.com/vue/production/api/SelfReferenceData',
        adaptor: new WebApiAdaptor(),
      }),
      pageSettings: { pageCount: 3 },
      services: [Page],
    };
  },
  provide: {
    treegrid: [Page],
  },
};
</script>
