The MSTest task is designed to run tests written with the test framework integrated into Microsoft Visual Studio. This test framework is commonly referred to as MSTest.

## How to use the MSTest Task 

Because the MsTest executable location varies between versions of Visual Studio and platform (x86 / x64) it is necessary to specify the location of mstest.exe. This is done by setting the 'command' instance variable of the configuration object. In addition to <i>command</i>, the <i>assemblies</i> variable must also be set to specify the DLL(s) which include MSTest tests.

For example:

<pre><code>desc "MSTest Test Runner Example"
mstest do |mstest|
	mstest.command = "MSpec/Machine.Specifications.ConsoleRunner.exe"
	mstest.assemblies "output/YourProject.Tests.dll"
end
</code></pre> 

Common locations of the MSTest executable are:

VS2008/x86 => 