Creating your own LogAnalyzer component involves two steps:
1. [Implement BaseLogAnalyzer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseLogAnalyzer) and write your override for the Analyze method.
2. [Implement BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseTreeViewRenderer) and write your override for the Render method; this step is optional in which case the framework will render your Analyzer results in a generic manner. If you want more flexibility on how your analysis results gets rendered, then implementing **BaseTreeViewRenderer** is the way to go.

