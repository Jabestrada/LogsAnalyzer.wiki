**TL;DR version**
1. Create class that inherits from [BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/blob/master/LogsAnalyzer.Renderers.WinForms/TreeView/BaseTreeViewRenderer.cs) (**LogsAnalyzer.Renderers.WinForms assembly**).
2. Override **AnalyzerType** property to return typeof(*&lt;YourCustomLogsAnalyzer&gt;*).
3. Override **SetAnalyzer** method to cast the BaseLogAnalyzer input parameter to your custom *YourCustomLogsAnalyzer* type.
4. Override **Render** method to return the root TreeNode that represents your custom LogAnalyzer analysis results. This root node may contain sub-nodes as dictated by your rendering code.

**Detailed version**

After [implementing BaseLogAnalyzer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseLogAnalyzer), the next step in rolling out your own LogAnalyzer component is to write a class the inherits from [BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/blob/master/LogsAnalyzer.Renderers.WinForms/TreeView/BaseTreeViewRenderer.cs)  that resides in the [LogsAnalyzer.Renderers.WinForms assembly](https://github.com/Jabestrada/LogsAnalyzer/tree/master/LogsAnalyzer.Renderers.WinForms) and requires the following implementations:
* **Type AnalyzerType** - should return typeof(*&lt;YourCustomLogsAnalyzer&gt;*). This information is required by the framework during the rendering phase to match LogAnalyzers with their respective renderer types.


    `public override Type AnalyzerType => typeof(RegexPatternMatchAnalyzer);`

* **void SetAnalyzer(BaseLogAnalyzer)** - The framework uses this method to pass in the BaseLogAnalyzer instance that generated the analysis results. Implementers simply cast the BaseLogAnalyzer parameter to the specific custom implementation type in order to gain access to the **Results** collection within the Render method.
        
        public override void SetAnalyzer(BaseLogAnalyzer analyzer) {
            Analyzer = analyzer as RegexPatternMatchAnalyzer;
        }

     


* **TreeNode Render()** - should return the root node that contains the logs analysis results. This root node may have child nodes of any practical depth as dictated by your rendering logic. BaseTreeViewRenderer also provides helpers functions for conveniently creating nodes along with common context-menu operations.

Below is the implementation of RegexPatternAnalysisTreeViewRenderer that illustrates the points discussed above:

    using LogsAnalyzer.Infrastructure.Analysis;
    using LogsAnalyzer.Infrastructure.Analysis.PatternMatch;
    using System;
    using System.Linq;
    using System.Windows.Forms;


    public class RegexPatternAnalysisTreeViewRenderer : BaseTreeViewRenderer {

        protected RegexPatternMatchAnalyzer Analyzer;

        public override Type AnalyzerType => typeof(RegexPatternMatchAnalyzer);

        public override TreeNode Render() {
            if (!Analyzer.Results.Any()) {
                return CreateNode($"No matches found for {Analyzer.DisplayName} using pattern \"{Analyzer.RegexPattern}\"");
            }

            var rootNode = CreateNode($"{Analyzer.DisplayName} matches found using pattern \"{Analyzer.RegexPattern}\": {Analyzer.Results.Count}");
            var matchesBySource = Analyzer.Results.GroupBy(e => e.Source,
                                                         (key, g) => new {
                                                             Source = key,
                                                             Matches = g.ToList()
                                                         });

            foreach (var matchGroup in matchesBySource) {
                var matchGroupNode = CreateNode($"{matchGroup.Source} ({matchGroup.Matches.Count})");
                ContextMenuStrips.Add(matchGroupNode, createContextMenuForLogFile(matchGroupNode, matchGroup.Source));
                foreach (var match in matchGroup.Matches) {
                    var textNode = CreateNode($"Ln {match.StartLineNumber}: {match.Text}");
                    ContextMenuStrips.Add(textNode, CreateCommonContextMenuStrip(textNode));
                    matchGroupNode.Nodes.Add(textNode);
                }
                rootNode.Nodes.Add(matchGroupNode);
            }

            return rootNode;
        }

        public override void SetAnalyzer(BaseLogAnalyzer analyzer) {
            Analyzer = analyzer as RegexPatternMatchAnalyzer;
        }

        private ContextMenuStrip createContextMenuForLogFile(TreeNode node, string source) {
            var contextMenuStrip = CreateCommonContextMenuStrip(node);
            contextMenuStrip.Items.Add(CreateOpenFileInNotepadPlusMenuItem("Open log file in Notepad++", source));
            return contextMenuStrip;
        }
    }


