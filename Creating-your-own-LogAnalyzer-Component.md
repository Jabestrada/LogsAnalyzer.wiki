Creating your own LogAnalyzer component involves two steps:
1. Implement **BaseLogAnalyzer** and write your override for the Analyze method.
2. Implement **BaseTreeViewRenderer** and write your override for the Render method; this step is optional in which case the framework will render your Analyzer results in a generic manner. If you want more flexibility on how your analysis results gets rendered, then implementing **BaseTreeViewRenderer** is the way to go.

# Implementing BaseLogAnalyzer 

**TL;DR version**
1. Create a class that inherits from BaseLogAnalyzer (LogsAnalyzer.Infrastructure assembly).
2. Override Analyze method where you evaluate if the current log entry is of interest to your component. Return true if so, otherwise return false.
3. Store each analysis result in Results property; you'll access those results during UI-rendering.


**Detailed version**

The BaseLogAnalyzer abstract class resides in the **LogsAnalyzer.Infrastructure assembly** and is the super class for LogAnalyzer components. The minimal interface is as follows:
* bool Analyze(string lineText, long lineNumber, string sourceName)
* List &lt;BaseAnalysisResult&gt; Results

During run-time, the framework will read the source file(s) and pass each line sequentially to the Analyze method of each LogAnalyzer component, along with the line number and the source (which is usually the log's file name). If a LogAnalyzer component finds the current log entry relevant to its purpose (e.g. found a particular keyword or matched a given regular expression), then the component should return true. By default, the framework will pass the same log entry to the next LogAnalyzer component regardless whether the previous component returned true or false. But by defining a short-circuit chain (via configuration), the framework will disregard other components in the chain if a preceding one returned true for a particular log entry.

The **List &lt;BaseAnalysisResult&gt; Results** property is intended to store analysis results which will be the basis for UI display during the rendering phase. During render time, you will have access to the same property and write your custom logic on how to display those results in the UI.

Below is a sample implementation that demonstrates the points discussed above:

    using LogAnalyzer.Infrastructure.Analysis;
    using System;
    using System.Text.RegularExpressions;
    public class RegexPatternMatchAnalyzer : BaseLogAnalyzer {
        private const int REGEX_MATCH_TIMEOUT = 3;
        public readonly string RegexPattern;
        private Regex _regex;
        public RegexPatternMatchAnalyzer(string regexPattern) {
            RegexPattern = regexPattern;
            _regex = new Regex(regexPattern, RegexOptions.IgnoreCase | 
                                             RegexOptions.Compiled, 
                               TimeSpan.FromSeconds(REGEX_MATCH_TIMEOUT));
        }
        public override bool Analyze(string lineText, long lineNumber, string sourceName) {
            Match m = null;
            try {
                m = _regex.Match(lineText);
                if (m.Success) {
                    Results.Add(new BaseAnalysisResult {
                        Text = m.Groups[0].Value,
                        Source = sourceName,
                        StartLineNumber = lineNumber,
                        EndLineNumber = lineNumber
                    });
                }
            }
            catch (RegexMatchTimeoutException) {
                // Error-handling code omitted for brevity
            }
            return (m != null && m.Success);
        }
    }
