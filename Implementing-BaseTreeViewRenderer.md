**TL;DR version**
1. Create class that inherits from [BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/blob/master/LogsAnalyzer.Renderers.WinForms/TreeView/BaseTreeViewRenderer.cs) (**LogsAnalyzer.Renderers.WinForms assembly**).
2. Override **AnalyzerType** property to return typeof(*&lt;YourCustomLogsAnalyzer&gt;*).
3. Override **SetAnalyzer** method to cast the BaseLogAnalyzer input parameter to your custom *YourCustomLogsAnalyzer* type.
4. Override **Render** method to return the root TreeNode that represents your custom LogAnalyzer analysis results. This root node may contain sub-nodes as dictated by your rendering code.

**Detailed version**

After [implementing BaseLogAnalyzer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseLogAnalyzer), the next step in rolling out your own LogAnalyzer component is to write a class the inherits from [BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/blob/master/LogsAnalyzer.Renderers.WinForms/TreeView/BaseTreeViewRenderer.cs)  that resides in the [LogsAnalyzer.Renderers.WinForms assembly](https://github.com/Jabestrada/LogsAnalyzer/tree/master/LogsAnalyzer.Renderers.WinForms) and requires the following implementations:
* **Type AnalyzerType** - should return typeof(*&lt;YourCustomLogsAnalyzer&gt;*). This information is required by the framework during the rendering phase to match LogAnalyzers with their respective renderer types.
* **void SetAnalyzer(BaseLogAnalyzer)** - The framework uses this method to pass in the BaseLogAnalyzer instance that generated the analysis results. Implementers simply cast the BaseLogAnalyzer parameter to the specific custom implementation type in order to gain access to the **Results** collection within the Render method.
* **TreeNode Render()** - should return the root node that contains the logs analysis results. This root node may have child nodes of any practical depth as dictated by your rendering logic. BaseTreeViewRenderer also provides helpers functions for conveniently creating nodes along with common context-menu operations.



