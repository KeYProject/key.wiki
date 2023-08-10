## Changes

### Highlights

* [Adding floating point support](https://git.key-project.org/key/key/-/merge_requests/403) ['Feature', 'MergeReady'] Alexander Weigl
46. 2022-02-21T14:54:23.908Z [implement JML asserts/assumes as standalone construct instead of transforming into blockcontracts](https://git.key-project.org/key/key/-/merge_requests/494) [] Florian Lanzinger
55. 2022-04-27T07:58:40.800Z [support \old() in jml asserts](https://git.key-project.org/key/key/-/merge_requests/533) ['Feature'] Florian Lanzinger


### Breaking changes
* [The minimum required JDK version is set to 11.](https://git.key-project.org/key/key/-/merge_requests/380) ['MergeReady'] Alexander Weigl

### Features

* [Bring INVISMT to KeY; Refactors SolverTypes](https://git.key-project.org/key/key/-/merge_requests/406) 
* [Performance: Switching sequents](https://git.key-project.org/key/key/-/merge_requests/482) (GUI)
* [Enables JavaDL data types in ghost and model fields](https://git.key-project.org/key/key/-/merge_requests/469) [] Alexander Weigl
* [Change SwitchToIf to create a if-else cascade](https://git.key-project.org/key/key/-/merge_requests/444) [] Florian Lanzinger
* [More proof script commands: hide and unhide.](https://git.key-project.org/key/key/-/merge_requests/486) [] Alexander Weigl
* [Logging](https://git.key-project.org/key/key/-/merge_requests/240) 

### 🐛 Bug Fixes

* Various bug fixes: [#1664](https://git.key-project.org/key/key/-/merge_requests/474), 
  [#1658](https://git.key-project.org/key/key/-/merge_requests/491),
  [#1652](https://git.key-project.org/key/key/-/merge_requests/495),
  [#1679](https://git.key-project.org/key/key/-/merge_requests/503),
  [#1681, #1682](https://git.key-project.org/key/key/-/merge_requests/507),
  [#1678](https://git.key-project.org/key/key/-/merge_requests/521),
  [#1685](https://git.key-project.org/key/key/-/merge_requests/512),
  [#1690](https://git.key-project.org/key/key/-/merge_requests/517),
  [#1706](https://git.key-project.org/key/key/-/merge_requests/538),
  [#1709](https://git.key-project.org/key/key/-/merge_requests/539),
  [#1684](https://git.key-project.org/key/key/-/merge_requests/511),
  [#1711](https://git.key-project.org/key/key/-/merge_requests/549),
  [#1707](https://git.key-project.org/key/key/-/merge_requests/601), 
  [#1723](https://git.key-project.org/key/key/-/merge_requests/587),
  [#1598](https://git.key-project.org/key/key/-/merge_requests/513),

[Solve missing plugin in shadowJar by adding `mergeServiceFiles()`](https://git.key-project.org/key/key/-/merge_requests/545) ['🐛 Bug'] Alexander Weigl
[Bug fixes from the IdentityHashMap case study](https://git.key-project.org/key/key/-/merge_requests/499) ['Review Request', '🐛 Bug', '🛠 Maintenance'] Alexander Weigl
[Remove highlighting artifacts in SequentView with Unicode symbols enabled](https://git.key-project.org/key/key/-/merge_requests/595) ['GUI', 'Review Request', '🐛 Bug'] Wolfram Pfeifer
[Immediately resize proof tree font](https://git.key-project.org/key/key/-/merge_requests/624) ['GUI', '🐛 Bug'] Arne Keller
[Keep original PositionInfo in ForToWhileTransformation](https://git.key-project.org/key/key/-/merge_requests/628) ['🐛 Bug'] Mike Schwörer
[Add triggers to textual representations of taclets](https://git.key-project.org/key/key/-/merge_requests/600) ['GUI', 'Test cases', '🐛 Bug'] Wolfram Pfeifer


[Second version of the fix for #1716: Check for correct polarity when applying taclets](https://git.key-project.org/key/key/-/merge_requests/616)

* [Fix three memory leaks](https://git.key-project.org/key/key/-/merge_requests/573)
* [Fix #1702: Allow declaration of function symbols in custom key file and to use them in JML via \dl](https://git.key-project.org/key/key/-/merge_requests/602) 
* [Fix leftover files that are not formatted properly](https://git.key-project.org/key/key/-/merge_requests/604)
* [Fix loop in strategy](https://git.key-project.org/key/key/-/merge_requests/129) 
* [Fix PosInProgram](https://git.key-project.org/key/key/-/merge_requests/621) 
* [Fix Z3 counterexample generation](https://git.key-project.org/key/key/-/merge_requests/623) 
* [Fix file filter for .proof.gz files](https://git.key-project.org/key/key/-/merge_requests/536) 
* [Fixed rule "wellFormedStoreObjectEQ"](https://git.key-project.org/key/key/-/merge_requests/526) 
* [Resolve "Taclet leaves a broken tree after failing to apply"](https://git.key-project.org/key/key/-/merge_requests/492)
* [Fix potential stack overflow in ExplorationStepsList](https://git.key-project.org/key/key/-/merge_requests/510)
* [Show message of the chained cause of the exception in IssueDialog](https://git.key-project.org/key/key/-/merge_requests/515) 



  
### 🛠 Maintenance
* [Update dependencies](https://git.key-project.org/key/key/-/merge_requests/467) 
* Clean up source repo [!470](https://git.key-project.org/key/key/-/merge_requests/470) [!471](https://git.key-project.org/key/key/-/merge_requests/471), 
* [Removal of the Eclipse Plugins](https://git.key-project.org/key/key/-/merge_requests/390) 
* [Recoder became part of thsi repo (Version 0.84 incl. KeY extensions)](https://git.key-project.org/key/key/-/merge_requests/424)
* [Clipboard: Replace nbsp from html document selection with normal spaces](https://git.key-project.org/key/key/-/merge_requests/480) 
* [Insert JML assume and assert statements in the right order](https://git.key-project.org/key/key/-/merge_requests/476) 
* [Make AbbrevMap::getTerm fulfill its contract and prevent a NPE](https://git.key-project.org/key/key/-/merge_requests/481)
* [No dependencies as local jar files](https://git.key-project.org/key/key/-/merge_requests/484)
* [Add documentation for TestTacletEquality and update oracle](https://git.key-project.org/key/key/-/merge_requests/473)
* [Fix IllegalArgumentException being thrown from IssueDialog](https://git.key-project.org/key/key/-/merge_requests/485)
* [Externalization of Interaction Logging](https://git.key-project.org/key/key/-/merge_requests/500) 
* [JUnit 5](https://git.key-project.org/key/key/-/merge_requests/489) 
* [Replay progress display](https://git.key-project.org/key/key/-/merge_requests/560) ['GUI'] Arne Keller
* 101. 2022-12-13T12:30:20.302Z [Autopilot Performance: hasModality](https://git.key-project.org/key/key/-/merge_requests/508) ['MergeReady', 'Prover Core', '🛠 Maintenance'] Julian Wiesler

91. 2022-11-28T16:05:33.188Z [Formatted rules](https://git.key-project.org/key/key/-/merge_requests/597) ['🛠 Maintenance'] Julian Wiesler

### Internal
* [Add Task runWithProfiler to execute key.ui with the  Java Flight Recoder](https://git.key-project.org/key/key/-/merge_requests/504) [] Alexander Weigl


* [Resolve "Parsing exception: undeclared variable in an assignable declaration"](https://git.key-project.org/key/key/-/merge_requests/506) 
* [Try to fix heap/permissions/threads example #1689](https://git.key-project.org/key/key/-/merge_requests/527) 

* [Repairing JML interpretation of equality on floats and doubles.](https://git.key-project.org/key/key/-/merge_requests/524) 

* [Load some (old) proofs with wrong/missing instantiations of \assumes in taclet app](https://git.key-project.org/key/key/-/merge_requests/516) ['Calculus', 'Feature', 'P:NORMAL', 'Proof Loading/Saving', 'Review Request', '🛠 Maintenance'] Alexander Weigl


* [Specialized version of RuleContext::getText in TextualJMLAssertStatement::getClauseText](https://git.key-project.org/key/key/-/merge_requests/479)

----

Data from gitlab for the changelog 

## Names 

{'Alicia Appelhagen', 'Alexander Weigl', 'Julian Wiesler', 'Benjamin Takacs', 'Richard Bubel', 'Michael Kirsten', 'Christian Hein', 'Arne Keller', 'Mike Schwörer', 'Wolfram Pfeifer', 'Florian Lanzinger', 'Samuel Teuber', 'Mattias Ulbrich'}

## MRs



47. 2022-02-28T19:41:57.290Z [ensure that the condition of a JML assert statement is always a formula (fixes #1698)](https://git.key-project.org/key/key/-/merge_requests/530) [] Florian Lanzinger
48. 2022-02-28T19:42:33.536Z [remove pointless extension of CreatingASTVisitor by MergeRuleUtils.CollectLocationVariablesVisitor](https://git.key-project.org/key/key/-/merge_requests/529) ['🛠 Maintenance'] Florian Lanzinger
52. 2022-04-13T21:13:30.443Z [suggested automation for seqPerm](https://git.key-project.org/key/key/-/merge_requests/531) ['Feature', 'Prover Core'] Mattias Ulbrich
53. 2022-04-13T21:20:03.822Z [Performance: pause tree updates while executing "Set All Goals Below to XX"](https://git.key-project.org/key/key/-/merge_requests/528) ['GUI', 'House Keeping :)'] Mattias Ulbrich
54. 2022-04-17T10:09:34.995Z [Multiplication for rule costs](https://git.key-project.org/key/key/-/merge_requests/541) [] Alexander Weigl
56. 2022-04-27T12:40:41.237Z [More descriptive names for result variables](https://git.key-project.org/key/key/-/merge_requests/542) ['Feature', 'GUI', 'Review Request'] Wolfram Pfeifer
57. 2022-04-28T09:39:18.924Z [implement some features of the jml assert wishlist #1700](https://git.key-project.org/key/key/-/merge_requests/532) ['GUI'] Florian Lanzinger
58. 2022-05-13T16:41:19.430Z [Check formatting  with Spotless](https://git.key-project.org/key/key/-/merge_requests/497) [] Alexander Weigl

61. 2022-06-02T12:13:32.591Z [Replace the hardcoded SolverType classes by .props files](https://git.key-project.org/key/key/-/merge_requests/514) [] Alexander Weigl
62. 2022-06-20T12:49:31.208Z [avoid creating proof obligations in ProofManagementDialog](https://git.key-project.org/key/key/-/merge_requests/554) [] Benjamin Takacs
64. 2022-06-24T12:27:26.686Z [Restore Information FlowTests](https://git.key-project.org/key/key/-/merge_requests/553) [] Benjamin Takacs
65. 2022-06-28T17:23:07.562Z [jdiv and jmod support in SMT translation via definitions.](https://git.key-project.org/key/key/-/merge_requests/547) ['MergeReady'] Mattias Ulbrich
67. 2022-08-25T07:11:35.790Z [fix ghost statements](https://git.key-project.org/key/key/-/merge_requests/566) [] Alexander Weigl
68. 2022-10-10T17:48:02.643Z [Fast fix: Do not run pipeline defined by the Jenkinsfile on "Master" worker](https://git.key-project.org/key/key/-/merge_requests/575) ['CI', '🛠 Maintenance'] Alexander Weigl
69. 2022-10-12T12:47:11.938Z [Split `testRunAllProofs` into two tasks](https://git.key-project.org/key/key/-/merge_requests/559) ['CI', 'MergeReady', '🛠 Maintenance'] Alexander Weigl
70. 2022-10-12T20:33:52.511Z [Remove space from taclet proof save file name](https://git.key-project.org/key/key/-/merge_requests/568) [] Mattias Ulbrich
71. 2022-10-12T21:12:24.130Z [Fix exception when parsing unknown source name in BuildingException](https://git.key-project.org/key/key/-/merge_requests/570) [] Mattias Ulbrich
72. 2022-10-12T21:14:35.050Z [Focus first cell in the taclet instantiation dialog on open](https://git.key-project.org/key/key/-/merge_requests/572) [] Mattias Ulbrich
73. 2022-10-13T12:09:57.412Z [Close more dialogs on escape press](https://git.key-project.org/key/key/-/merge_requests/571) [] Mattias Ulbrich
74. 2022-10-13T17:09:13.752Z [ChoiceExpr: En-/Disabling taclets/goal templates using boolean expression](https://git.key-project.org/key/key/-/merge_requests/574) [] Alexander Weigl
75. 2022-10-14T11:41:27.704Z [Disable exploration tree updates when disabled](https://git.key-project.org/key/key/-/merge_requests/569) [] Florian Lanzinger
76. 2022-10-14T19:45:21.653Z [Temporarily disable reloading sort.proof.gz because of #1720](https://git.key-project.org/key/key/-/merge_requests/580) ['IgnoredTests'] Florian Lanzinger
80. 2022-10-15T19:54:53.120Z [Housekeeping: Logging](https://git.key-project.org/key/key/-/merge_requests/540) [] Alexander Weigl
81. 2022-10-28T13:13:19.346Z [Apply Spotless to code base: Source code reformatting (no license headers)](https://git.key-project.org/key/key/-/merge_requests/584) ['Review Request', '🛠 Maintenance'] Wolfram Pfeifer
82. 2022-11-04T17:20:27.942Z [Spotless: Don't join manually split lines](https://git.key-project.org/key/key/-/merge_requests/586) [] Wolfram Pfeifer
83. 2022-11-11T13:51:05.697Z [Translating DL contracts to JML](https://git.key-project.org/key/key/-/merge_requests/375) ['MergeReady'] Alexander Weigl
84. 2022-11-11T18:26:16.251Z [Disable proof_references + symbolic_execution](https://git.key-project.org/key/key/-/merge_requests/589) [] Alexander Weigl
85. 2022-11-12T13:14:18.756Z [Stop the message about java_profile.jfr](https://git.key-project.org/key/key/-/merge_requests/590) [] Wolfram Pfeifer
86. 2022-11-12T16:52:23.420Z [Suppress logback message before configuration](https://git.key-project.org/key/key/-/merge_requests/591) [] Alexander Weigl
87. 2022-11-13T14:38:38.919Z [Tooltip for the exloration status label](https://git.key-project.org/key/key/-/merge_requests/592) [] Alexander Weigl
88. 2022-11-13T17:54:35.951Z [New shell script to separate allowed_fail tests on Jenkins](https://git.key-project.org/key/key/-/merge_requests/593) ['CI', '🛠 Maintenance'] Alexander Weigl

90. 2022-11-26T13:32:54.288Z [Add gen folder to gitignore](https://git.key-project.org/key/key/-/merge_requests/598) [] Alexander Weigl
92. 2022-11-29T14:39:46.569Z [Fix widening casts and boxing of extension primitive types like bigint](https://git.key-project.org/key/key/-/merge_requests/583) [] Julian Wiesler
93. 2022-11-29T21:47:56.125Z [New rules from the sorting case study](https://git.key-project.org/key/key/-/merge_requests/567) ['Feature'] Julian Wiesler
98. 2022-12-04T14:03:19.136Z [Improved taclet error reporting](https://git.key-project.org/key/key/-/merge_requests/603) [] Richard Bubel
100. 2022-12-09T23:02:53.080Z [Improve smt solver checking on windows](https://git.key-project.org/key/key/-/merge_requests/609) ['🛠 Maintenance'] Julian Wiesler
102. 2022-12-21T21:22:47.264Z [A collection for some (straight forward) of the SonarQube reliability bugs](https://git.key-project.org/key/key/-/merge_requests/618)
103. 2022-12-22T02:51:50.422Z [Prepare build.gradle scripts for Gradle 8.0](https://git.key-project.org/key/key/-/merge_requests/620)
104. 2022-12-22T08:42:08.074Z [Some code cleanup](https://git.key-project.org/key/key/-/merge_requests/619) [] Richard Bubel
107. 2023-01-04T17:28:54.854Z [Improve naming in recently used files dropdown](https://git.key-project.org/key/key/-/merge_requests/622) ['Feature', 'GUI'] Julian Wiesler
108. 2023-01-05T12:59:54.906Z [Fix typo in comment](https://git.key-project.org/key/key/-/merge_requests/625) ['Documentation'] Christian Hein

111. 2023-01-09T19:19:16.597Z [Gui: Update log button, use Desktop.open instead of edit, fix an exception and log format on windows](https://git.key-project.org/key/key/-/merge_requests/610) [] Julian Wiesler
113. 2023-01-17T16:35:07.012Z [Move subprojects to top level](https://git.key-project.org/key/key/-/merge_requests/605) ['CI', 'Review Request', '🛠 Maintenance'] Wolfram Pfeifer
114. 2023-01-20T10:06:21.809Z [Update Checkstyle configuration to latest Checkstyle version](https://git.key-project.org/key/key/-/merge_requests/631) ['🛠 Maintenance'] Arne Keller
115. 2023-01-20T13:26:19.916Z [Reducing the binary filesize by only including the necessary example files](https://git.key-project.org/key/key/-/merge_requests/626) ['Deployment'] Mattias Ulbrich
116. 2023-01-22T07:54:05.246Z [Redux additions](https://git.key-project.org/key/key/-/merge_requests/588) [] Julian Wiesler
117. 2023-01-22T18:50:03.177Z [Run the Javac compiler on loading](https://git.key-project.org/key/key/-/merge_requests/581) ['Reviewer Feedback'] Wolfram Pfeifer
119. 2023-01-28T14:54:01.596Z [Always load correct example on double click](https://git.key-project.org/key/key/-/merge_requests/632) ['GUI', 'MergeReady'] Arne Keller
120. 2023-01-28T17:52:01.600Z [Add a setting for UI look and feel](https://git.key-project.org/key/key/-/merge_requests/635) ['GUI', 'MergeReady'] Arne Keller
121. 2023-01-28T18:21:59.666Z [Files for Github Actions](https://git.key-project.org/key/key/-/merge_requests/634) ['CI', '🛠 Maintenance'] Alexander Weigl
122. 2023-01-29T08:58:57.871Z [TokenMgrErr in issue dialogs](https://git.key-project.org/key/key/-/merge_requests/633) ['GUI', 'MergeReady', 'Review Request'] Mattias Ulbrich
123. 2023-01-29T17:42:51.913Z [Un-clutter the context menus in the proof tree view](https://git.key-project.org/key/key/-/merge_requests/611) ['GUI', 'MergeReady', '🛠 Maintenance'] Julian Wiesler
124. 2023-01-29T17:44:31.285Z [Add possibility to check for unsupported properties keys to SettingsConverter and clean up the class](https://git.key-project.org/key/key/-/merge_requests/638) ['Reviewer Feedback'] Alicia Appelhagen
