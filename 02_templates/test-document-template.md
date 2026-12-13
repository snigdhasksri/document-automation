# [Test Name] Test
 
## Overview
 
[Paragraph 1: What the monitored technology is. Describe its role, how it works at a high level, and the benefit it provides. Avoid marketing language.]
 
[Paragraph 2: Why it should be monitored. Describe the operational risk of not monitoring it, such as outages, degraded performance, lost redundancy, or capacity problems. Explain what administrators need to know and why that information is time-sensitive.]
 
[Paragraph 3: How this test monitors it. Describe what the test connects to, what it queries or collects, what it reports, and what alerts it raises. Name the test in bold on first mention, for example **[Test Name]**.]
 
## Configurable parameters for the [Test Name] test
 
| Parameter | Description |
|---|---|
| Test Period | How often the test should run. |
| Host | The IP address or host name of the server that the test monitors. |
| Port | The port at which the specified host listens. By default, this is [default port]. |
| SSL | Set this flag to Yes if the server requires SSL connectivity. Set it to No otherwise. By default, this flag is set to No. |
| [Test-specific parameter] | [Describe what the parameter controls. State the default value, and for Yes/No flags, state both outcomes.] |
| [Test-specific parameter] | [Description.] |
| DD Frequency | Refers to the frequency with which detailed diagnosis measures are generated. The default is 1:1, meaning detailed diagnosis is generated for every measurement period. |
| Detailed Diagnosis | To make diagnosis more efficient and accurate, the monitoring agent embeds an optional detailed diagnostic capability. With this capability, the agent can dynamically run diagnostics when the test detects a problem, and report the root cause in the detailed diagnosis view. Set this flag to On to enable the detailed diagnosis capability for this test, or Off to disable it. |
 
## Measurements made by the [Test Name] test
 
| Measurement | Description | Measurement Unit | Interpretation |
|---|---|---|---|
| [Measurement 1] | [What the measure reports, in one or two sentences.] | [Unit, for example Number, Mins, Secs, Percent, MB, or Yes/No] | [Normal value, abnormal value, and the action an administrator should take. For discrete values, state each value and its meaning. Mention detailed diagnosis if it is available for this measure.] |
| [Measurement 2] | [Description.] | [Unit] | [Interpretation.] |
 