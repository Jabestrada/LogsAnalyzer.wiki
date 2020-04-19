Implementing your own LogAnalyzer component involves 3 steps:
1. [Implement BaseLogAnalyzer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseLogAnalyzer) and write your override for the Analyze method.
2. [Implement BaseTreeViewRenderer](https://github.com/Jabestrada/LogsAnalyzer/wiki/Implementing-BaseTreeViewRenderer) and write your override for the Render method; this step is optional in which case the framework will render your Analyzer results in a generic manner. If you want more flexibility on how your analysis results gets rendered, then implementing **BaseTreeViewRenderer** is the way to go.
3. [Deploy your custom LogAnalyzer component](https://github.com/Jabestrada/LogsAnalyzer/wiki/Deploying-your-LogAnalyzer-Component) via configuration.
