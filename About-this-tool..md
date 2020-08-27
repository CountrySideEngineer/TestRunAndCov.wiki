<h1>What's TestRunAndCov?</h1>
This is a tool developed in python version 3 to run test and get the coverage of it.<br>
Many of projects I've participated in did not have an environment to automatically execute test created during development.<br>
The tests were run manually one by one every time.<br>
Also, the coverage of the test was measured by executing another command.<br>
I ran the test step by step in debugger, inspected the code covered by run, and painted the codes printed on a paper.<br>
To solve these inefficient environments, this tool runs registered tests and measure coverage.<br>
<h1>How to use?</h1>
This tool runs on python3.
<h2>Setup tool configuration</h2>
Setup configuration of tool by editing a file in a sequence below.:
<ol>
<li>Get this tool by clone or downloading the zip file from github.</li>
<li>Change _TestAutoRun_config.xml to TestAutoRun_config.xml in root/dev folder.</li>
<li>Setup the name and path to tool to run tests and coverage in the xml file.<br>
The name of attributes and the value to set it are below.:
<table>
<caption>Runner Tag</caption>
<tr><th>attribute</th><th>Value to set</th></tr>
<tr><td>name</td><td>Name of file to run test without extension.</td></tr>
<tr><td>path</td><td>Path to folder to the tool set into a "name" attribute is contained.<br>
The path should is ended by "\".</td></tr>
</table>
<table>
<caption>Coverage Tag</caption>
<tr><th>attribute</th><th>Value to set</th></tr>
<tr><td>name</td><td>Name of file to get coverage without extension.</td></tr>
<tr><td>path</td><td>Path to folder to the tool set into a "name" attribute is contained.<br>
The path should is ended by "\".</td></tr>
</table>
<table>
<caption>ReportGenerator Tag</caption>
<tr><th>attribute</th><th>Value to set</th></tr>
<tr><td>name</td><td>Name of file to generate report from the result of unit test and coverage without extension.</td></tr>
<tr><td>path</td><td>Path to folder to the tool set into a "name" attribute is contained.<br>
The path should is ended by "\".</td></tr>
</table>
</li>
</ol>
<h2>Regist target test file.</h2>
After setup the tool, regist target test by editing a file in a sequence below.:
<ol>
<li>Change _Targets.xml to Targets.xml in root/dev folder.</li>
<li>Setup the name of file, that of extension, and the path to the file in UnitTest tag.<br>
<table>
<caption>Setup the UnitTest tag.</caption.
<tr><th>attribute</th><th>Vaue to set</th></tr>
<tr><td>name</td><td>Name of test file without extension.</td></tr>
<tr><td>ext</td><td>Extension of the file set to "name" attribute.</td></tr>
<tr><td>path</td><td>Path to folder to the tool set into a "name" attribute is contained.<br>
The path should is ended by "\".</td></tr>
</table>
</li></ol>
<h1>Run the tool.</h1>
After the tool configuration and test registration, run the tool by double click the python file, TestRunAndCovMain.py.
<h1>Result</h1>
The result of the test is output in html folder.<br>
The top of result is "index.html".
