### Upgrade angular building blocks and code generator packages to v15.0.x

```diff
package.json

-    "@enigmatry/entry-components": "1.14.x or 1.15.x",
-    "@enigmatry/entry-form": "1.14.x or 1.15.x",
-    "@enigmatry/entry-table": "1.14.x or 1.15.x",
+    "@enigmatry/entry-components": "15.0.0",
+    "@enigmatry/entry-form": "15.0.0"

-   "@enigmatry/eslint-config": "1.14.x or 1.15.x",
-   "@enigmatry/scss-foundation": "1.14.x or 1.15.x",
-   "@enigmatry/stylelint-config": "1.14.x or 1.15.x",
+   "@enigmatry/eslint-config": "15.0.0",
+   "@enigmatry/scss-foundation": "15.0.0",
+   "@enigmatry/stylelint-config": "15.0.0",
```

Update code generator NuGet packages to v15.0.x

```diff
Directory.Packages.props
-   <PackageVersion Include="Enigmatry.Entry.CodeGeneration.Configuration" Version="1.1.xxx" />
-   <PackageVersion Include="Enigmatry.Entry.CodeGeneration.Validation" Version="1.1.xxx" />
+   <PackageVersion Include="Enigmatry.Entry.CodeGeneration.Configuration" Version="15.0.0" />
+   <PackageVersion Include="Enigmatry.Entry.CodeGeneration.Validation" Version="15.0.0" />
```
