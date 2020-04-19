**TL;DR version**
1. Create class that inherits from **BaseTreeViewRenderer** (**LogsAnalyzer.Renderers.WinForms assembly**).
2. Override **AnalyzerType** property to return typeof(*&lt;YourCustomLogsAnalyzer&gt;*).
3. Override **SetAnalyzer** method to cast the BaseLogAnalyzer input parameter to your custom *YourCustomLogsAnalyzer* type.
4. Override **Render** method to return the root TreeNode that represents your custom LogAnalyzer analysis results. This root node may contain sub-nodes as dictated by your rendering code.

**Detailed version**