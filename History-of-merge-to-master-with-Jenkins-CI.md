Build #14 (Mar 12, 2020 10:20:38 AM)
add description
	No changes.
	
Started by user admin

	Revision: fe46398756b0140472eb37a044101da9e51ddb6f
refs/remotes/origin/master


**_**### # console output:**_**
Started by user admin
Running as SYSTEM
Building in workspace C:\Program Files (x86)\Jenkins\workspace\soen341
No credentials specified
 > git.exe rev-parse --is-inside-work-tree # timeout=10
Fetching changes from the remote Git repository
 > git.exe config remote.origin.url https://github.com/nabilalamgir/soen_341.git # timeout=10
Fetching upstream changes from https://github.com/nabilalamgir/soen_341.git
 > git.exe --version # timeout=10
 > git.exe fetch --tags --force --progress -- https://github.com/nabilalamgir/soen_341.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe rev-parse "refs/remotes/origin/master^{commit}" # timeout=10
 > git.exe rev-parse "refs/remotes/origin/origin/master^{commit}" # timeout=10
Checking out Revision fe46398756b0140472eb37a044101da9e51ddb6f (refs/remotes/origin/master)
 > git.exe config core.sparsecheckout # timeout=10
 > git.exe checkout -f fe46398756b0140472eb37a044101da9e51ddb6f # timeout=10
Commit message: "Merge pull request #83 from nabilalamgir/MilanSprint4"
 > git.exe rev-list --no-walk fe46398756b0140472eb37a044101da9e51ddb6f # timeout=10
[soen341] $ cmd /c call C:\WINDOWS\TEMP\jenkins4455851267306625042.bat

C:\Program Files (x86)\Jenkins\workspace\soen341>"C:\Users\mamiri\.nuget\nuget.exe" restore BaseProject#1/SOEN341InstagramReplica/SOEN341InstagramReplica.sln 
MSBuild auto-detection: using msbuild version '15.9.21.664' from 'C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\bin'.
All packages listed in packages.config are already installed.

C:\Program Files (x86)\Jenkins\workspace\soen341>exit 0 
Path To MSBuild.exe: C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\amd64\MSBuild.exe
Executing the command cmd.exe /C " chcp 1252 & "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\amd64\MSBuild.exe" BaseProject#1/SOEN341InstagramReplica/SOEN341InstagramReplica.sln " && exit %%ERRORLEVEL%% from C:\Program Files (x86)\Jenkins\workspace\soen341
[soen341] $ cmd.exe /C " chcp 1252 & "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\amd64\MSBuild.exe" BaseProject#1/SOEN341InstagramReplica/SOEN341InstagramReplica.sln " && exit %%ERRORLEVEL%%
Active code page: 1252
Microsoft (R) Build Engine version 15.9.21+g9802d43bc3 for .NET Framework
Copyright (C) Microsoft Corporation. All rights reserved.

Building the projects in this solution one at a time. To enable parallel build, please add the "/m" switch.
Build started 3/12/2020 10:20:42 AM.
Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.sln" on node 1 (default targets).
ValidateSolutionConfiguration:
  Building solution configuration "Debug|Any CPU".
Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.sln" (1) is building "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica\SOEN341InstagramReplica.csproj" (2) on node 1 (default targets).
EntityDeployNonEmbeddedResources:
Skipping target "EntityDeployNonEmbeddedResources" because it has no outputs.
EntityDeployEmbeddedResources:
Skipping target "EntityDeployEmbeddedResources" because all output files are up-to-date with respect to the input files.
GenerateTargetFrameworkMonikerAttribute:
Skipping target "GenerateTargetFrameworkMonikerAttribute" because all output files are up-to-date with respect to the input files.
CoreCompile:
Skipping target "CoreCompile" because all output files are up-to-date with respect to the input files.
_CopyFilesMarkedCopyLocal:
  Touching "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica\obj\Debug\SOEN341InstagramReplica.csproj.CopyComplete".
_CopyAppConfigFile:
Skipping target "_CopyAppConfigFile" because all output files are up-to-date with respect to the input files.
CopyFilesToOutputDirectory:
  SOEN341InstagramReplica -> C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica\bin\SOEN341InstagramReplica.dll
Done Building Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica\SOEN341InstagramReplica.csproj" (default targets).
Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.sln" (1) is building "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.Tests\SOEN341InstagramReplica.Tests.csproj" (3) on node 1 (default targets).
GenerateTargetFrameworkMonikerAttribute:
Skipping target "GenerateTargetFrameworkMonikerAttribute" because all output files are up-to-date with respect to the input files.
CoreCompile:
Skipping target "CoreCompile" because all output files are up-to-date with respect to the input files.
_CopyFilesMarkedCopyLocal:
  Touching "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.Tests\obj\Debug\SOEN341InstagramReplica.Tests.csproj.CopyComplete".
_CopyOutOfDateSourceItemsToOutputDirectory:
Skipping target "_CopyOutOfDateSourceItemsToOutputDirectory" because all output files are up-to-date with respect to the input files.
_CopyAppConfigFile:
Skipping target "_CopyAppConfigFile" because all output files are up-to-date with respect to the input files.
CopyFilesToOutputDirectory:
  SOEN341InstagramReplica.Tests -> C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.Tests\bin\Debug\SOEN341InstagramReplica.Tests.dll
Done Building Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.Tests\SOEN341InstagramReplica.Tests.csproj" (default targets).
Done Building Project "C:\Program Files (x86)\Jenkins\workspace\soen341\BaseProject#1\SOEN341InstagramReplica\SOEN341InstagramReplica.sln" (default targets).

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:01.40
Finished: SUCCESS
