Angular building blocks and code generator packages should be updated to the same major version ```v15.0.x```. 

Breaking changes:
* entry-table import should be changed from @enigmatry/entry-table to @enigmatry/entry-components/table
 
```diff
-   import { EntryTableModule } from '@enigmatry/entry-table';
+   import { EntryTableModule } from '@enigmatry/entry-components/table';
```

For more details, you can check the [PR](https://dev.azure.com/enigmatry/Enigmatry%20Blueprint%20Template/_git/enigmatry-blueprint-template/pullrequest/9271) for upgrading packages in the Blueprint Template.
