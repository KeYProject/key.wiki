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
* [suggested automation for seqPerm](https://git.key-project.org/key/key/-/merge_requests/531) ['Feature', 'Prover Core'] Mattias Ulbrich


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
47. 2022-02-28T19:41:57.290Z [ensure that the condition of a JML assert statement is always a formula (fixes #1698)](https://git.key-project.org/key/key/-/merge_requests/530) [] Florian Lanzinger



  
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
* [Autopilot Performance: hasModality](https://git.key-project.org/key/key/-/merge_requests/508) ['MergeReady', 'Prover Core', '🛠 Maintenance'] Julian Wiesler
* [Formatted rules](https://git.key-project.org/key/key/-/merge_requests/597) ['🛠 Maintenance'] Julian Wiesler
* [remove pointless extension of CreatingASTVisitor by MergeRuleUtils.CollectLocationVariablesVisitor](https://git.key-project.org/key/key/-/merge_requests/529) 
* [A collection for some (straight forward) of the SonarQube reliability bugs](https://git.key-project.org/key/key/-/merge_requests/618)
* [Prepare build.gradle scripts for Gradle 8.0](https://git.key-project.org/key/key/-/merge_requests/620)
* [Some code cleanup](https://git.key-project.org/key/key/-/merge_requests/619) [] Richard Bubel
* [Improve naming in recently used files dropdown](https://git.key-project.org/key/key/-/merge_requests/622) ['Feature', 'GUI'] Julian Wiesler
* [Improve smt solver checking on windows](https://git.key-project.org/key/key/-/merge_requests/609) ['🛠 Maintenance'] Julian Wiesler
* [Update Checkstyle configuration to latest Checkstyle version](https://git.key-project.org/key/key/-/merge_requests/631) ['🛠 Maintenance'] Arne Keller
* [Un-clutter the context menus in the proof tree view](https://git.key-project.org/key/key/-/merge_requests/611) ['GUI', 'MergeReady', '🛠 Maintenance'] Julian Wiesler
* [Performance: pause tree updates while executing "Set All Goals Below to XX"](https://git.key-project.org/key/key/-/merge_requests/528) ['GUI', 'House Keeping :)'] Mattias Ulbrich
* [Translating DL contracts to JML](https://git.key-project.org/key/key/-/merge_requests/375) ['MergeReady'] Alexander Weigl


### Internal
* [Add Task runWithProfiler to execute key.ui with the  Java Flight Recoder](https://git.key-project.org/key/key/-/merge_requests/504) [] Alexander Weigl
* [Resolve "Parsing exception: undeclared variable in an assignable declaration"](https://git.key-project.org/key/key/-/merge_requests/506) 
* [Try to fix heap/permissions/threads example #1689](https://git.key-project.org/key/key/-/merge_requests/527) 
* [Repairing JML interpretation of equality on floats and doubles.](https://git.key-project.org/key/key/-/merge_requests/524) 
* [Load some (old) proofs with wrong/missing instantiations of \assumes in taclet app](https://git.key-project.org/key/key/-/merge_requests/516) 
* [Specialized version of RuleContext::getText in TextualJMLAssertStatement::getClauseText](https://git.key-project.org/key/key/-/merge_requests/479)

----

Data from gitlab for the changelog 

## Names 

Alicia Appelhagen, Alexander Weigl, Julian Wiesler', Benjamin Takacs, Richard Bubel, Michael Kirsten, Christian Hein, Arne Keller, Mike Schwörer, 
Wolfram Pfeifer, Florian Lanzinger, Samuel Teuber, Mattias Ulbrich

## MRs

[Multiplication for rule costs](https://git.key-project.org/key/key/-/merge_requests/541) [] Alexander Weigl
[More descriptive names for result variables](https://git.key-project.org/key/key/-/merge_requests/542) ['Feature', 'GUI', 'Review Request'] Wolfram Pfeifer
[implement some features of the jml assert wishlist #1700](https://git.key-project.org/key/key/-/merge_requests/532) ['GUI'] Florian Lanzinger
[Check formatting  with Spotless](https://git.key-project.org/key/key/-/merge_requests/497) [] Alexander Weigl
[Replace the hardcoded SolverType classes by .props files](https://git.key-project.org/key/key/-/merge_requests/514) [] Alexander Weigl
[avoid creating proof obligations in ProofManagementDialog](https://git.key-project.org/key/key/-/merge_requests/554) [] Benjamin Takacs
[Restore Information FlowTests](https://git.key-project.org/key/key/-/merge_requests/553) [] Benjamin Takacs
[jdiv and jmod support in SMT translation via definitions.](https://git.key-project.org/key/key/-/merge_requests/547) ['MergeReady'] Mattias Ulbrich
[fix ghost statements](https://git.key-project.org/key/key/-/merge_requests/566) [] Alexander Weigl
[Fast fix: Do not run pipeline defined by the Jenkinsfile on "Master" worker](https://git.key-project.org/key/key/-/merge_requests/575) ['CI', '🛠 Maintenance'] Alexander Weigl
[Split `testRunAllProofs` into two tasks](https://git.key-project.org/key/key/-/merge_requests/559) ['CI', 'MergeReady', '🛠 Maintenance'] Alexander Weigl
[Remove space from taclet proof save file name](https://git.key-project.org/key/key/-/merge_requests/568) [] Mattias Ulbrich
[Fix exception when parsing unknown source name in BuildingException](https://git.key-project.org/key/key/-/merge_requests/570) [] Mattias Ulbrich
[Focus first cell in the taclet instantiation dialog on open](https://git.key-project.org/key/key/-/merge_requests/572) [] Mattias Ulbrich
[Close more dialogs on escape press](https://git.key-project.org/key/key/-/merge_requests/571) [] Mattias Ulbrich
[ChoiceExpr: En-/Disabling taclets/goal templates using boolean expression](https://git.key-project.org/key/key/-/merge_requests/574) [] Alexander Weigl
[Disable exploration tree updates when disabled](https://git.key-project.org/key/key/-/merge_requests/569) [] Florian Lanzinger
[Temporarily disable reloading sort.proof.gz because of #1720](https://git.key-project.org/key/key/-/merge_requests/580) ['IgnoredTests'] Florian Lanzinger
[Housekeeping: Logging](https://git.key-project.org/key/key/-/merge_requests/540) [] Alexander Weigl
[Apply Spotless to code base: Source code reformatting (no license headers)](https://git.key-project.org/key/key/-/merge_requests/584) ['Review Request', '🛠 Maintenance'] Wolfram Pfeifer
[Spotless: Don't join manually split lines](https://git.key-project.org/key/key/-/merge_requests/586) [] Wolfram Pfeifer
[Disable proof_references + symbolic_execution](https://git.key-project.org/key/key/-/merge_requests/589) [] Alexander Weigl
[Stop the message about java_profile.jfr](https://git.key-project.org/key/key/-/merge_requests/590) [] Wolfram Pfeifer
[Suppress logback message before configuration](https://git.key-project.org/key/key/-/merge_requests/591) [] Alexander Weigl
[Tooltip for the exloration status label](https://git.key-project.org/key/key/-/merge_requests/592) [] Alexander Weigl
[New shell script to separate allowed_fail tests on Jenkins](https://git.key-project.org/key/key/-/merge_requests/593) ['CI', '🛠 Maintenance'] Alexander Weigl

[Add gen folder to gitignore](https://git.key-project.org/key/key/-/merge_requests/598) [] Alexander Weigl
[Fix widening casts and boxing of extension primitive types like bigint](https://git.key-project.org/key/key/-/merge_requests/583) [] Julian Wiesler
[New rules from the sorting case study](https://git.key-project.org/key/key/-/merge_requests/567) ['Feature'] Julian Wiesler
[Improved taclet error reporting](https://git.key-project.org/key/key/-/merge_requests/603) [] Richard Bubel
 

[Gui: Update log button, use Desktop.open instead of edit, fix an exception and log format on windows](https://git.key-project.org/key/key/-/merge_requests/610) [] Julian Wiesler
[Move subprojects to top level](https://git.key-project.org/key/key/-/merge_requests/605) ['CI', 'Review Request', '🛠 Maintenance'] Wolfram Pfeifer
[Reducing the binary filesize by only including the necessary example files](https://git.key-project.org/key/key/-/merge_requests/626) ['Deployment'] Mattias Ulbrich
[Redux additions](https://git.key-project.org/key/key/-/merge_requests/588) [] Julian Wiesler
[Run the Javac compiler on loading](https://git.key-project.org/key/key/-/merge_requests/581) ['Reviewer Feedback'] Wolfram Pfeifer
[Always load correct example on double click](https://git.key-project.org/key/key/-/merge_requests/632) ['GUI', 'MergeReady'] Arne Keller
[Add a setting for UI look and feel](https://git.key-project.org/key/key/-/merge_requests/635) ['GUI', 'MergeReady'] Arne Keller
[Files for Github Actions](https://git.key-project.org/key/key/-/merge_requests/634) ['CI', '🛠 Maintenance'] Alexander Weigl
[TokenMgrErr in issue dialogs](https://git.key-project.org/key/key/-/merge_requests/633) ['GUI', 'MergeReady', 'Review Request'] Mattias Ulbrich
[Add possibility to check for unsupported properties keys to SettingsConverter and clean up the class](https://git.key-project.org/key/key/-/merge_requests/638) ['Reviewer Feedback'] Alicia Appelhagen

## Changes (from GitHub nightly build)

* Fix NPE when no look and feel is configured by @FliegendeWurst in https://github.com/KeYProject/key/pull/3005
* Install SMT solvers for CI testing by @wadoon in https://github.com/KeYProject/key/pull/3001
* Fix branch name in Checkstyle script by @FliegendeWurst in https://github.com/KeYProject/key/pull/3015
* Update issue templates by @WolframPfeifer in https://github.com/KeYProject/key/pull/3004
* Fix use of unsupported string templates by @ChristianHein in https://github.com/KeYProject/key/pull/3011
* Update tests.yml by @wadoon in https://github.com/KeYProject/key/pull/3017
* Spec math mode by @jwiesler in https://github.com/KeYProject/key/pull/3014
* Fix construction of Javac issue dialog by @FliegendeWurst in https://github.com/KeYProject/key/pull/3008
* Report location on error in constant evaluation by @FliegendeWurst in https://github.com/KeYProject/key/pull/3025
* Draft: Fix javacc deprecation warning by @jwiesler in https://github.com/KeYProject/key/pull/3016
* Small tweaks to proof script engine by @mattulbrich in https://github.com/KeYProject/key/pull/3020
* Fix handling of multiline log messages by @FliegendeWurst in https://github.com/KeYProject/key/pull/3033
* Proof tree view: Multiple small changes for readability by @jwiesler in https://github.com/KeYProject/key/pull/3012
* New .git-blame-ignore-revs after history rewrite by @FliegendeWurst in https://github.com/KeYProject/key/pull/3036
* Avoid tooltip NPE for incomplete proof nodes by @FliegendeWurst in https://github.com/KeYProject/key/pull/3037
* Upload HTML test report by @wadoon in https://github.com/KeYProject/key/pull/3010
* Activate Z3 if no other SMT solver is configured by @FliegendeWurst in https://github.com/KeYProject/key/pull/3048
* Re-enable previously disabled tests by @FliegendeWurst in https://github.com/KeYProject/key/pull/3043
* Create dependabot.yml by @wadoon in https://github.com/KeYProject/key/pull/3002
* Selection history (back + forward button) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3006
* Artiweb comment workflow by @jwiesler in https://github.com/KeYProject/key/pull/3047
* Report better error for missing model method by @FliegendeWurst in https://github.com/KeYProject/key/pull/3041
* Miscellaneous cleanups (unused classes removed etc.) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3044
* Fix #3035 by @jwiesler in https://github.com/KeYProject/key/pull/3045
* Add `merge_group` event to checks by @wadoon in https://github.com/KeYProject/key/pull/3060
* Allow user to select any installed LaF by @FliegendeWurst in https://github.com/KeYProject/key/pull/3038
* Register modifier when parsing JML spec by @FliegendeWurst in https://github.com/KeYProject/key/pull/3040
* Formatter by @jwiesler in https://github.com/KeYProject/key/pull/3034
* Read \profile and \settings once (fixes #1738) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3007
* Position information overhaul by @jwiesler in https://github.com/KeYProject/key/pull/3049
* Enabling Java 17 for unit-tests by @wadoon in https://github.com/KeYProject/key/pull/3039
* Fix ProofTreeView NPE by @jwiesler in https://github.com/KeYProject/key/pull/3070
* Fix program element printing in proof saver by @FliegendeWurst in https://github.com/KeYProject/key/pull/3073
* Generic undo button for user actions by @FliegendeWurst in https://github.com/KeYProject/key/pull/3009
* Remove sonarqube from readme by @jwiesler in https://github.com/KeYProject/key/pull/3077
* Proof slicing extension by @FliegendeWurst in https://github.com/KeYProject/key/pull/3026
* Expand oss nodes by @jwiesler in https://github.com/KeYProject/key/pull/3061
* Overflow checking by @jwiesler in https://github.com/KeYProject/key/pull/3027
* Logging cleanup by @jwiesler in https://github.com/KeYProject/key/pull/3093
* Fix some positions being offset by @jwiesler in https://github.com/KeYProject/key/pull/3084
* set an import order for Java code by @wadoon in https://github.com/KeYProject/key/pull/3094
* JUnit XML files for optional-tests by @wadoon in https://github.com/KeYProject/key/pull/3096
* Update of the test oracles files of key.core.symbolic_execution by @wadoon in https://github.com/KeYProject/key/pull/3095
* Better artiweb comment workflow by @jwiesler in https://github.com/KeYProject/key/pull/3097
* Code cleanup by @jwiesler in https://github.com/KeYProject/key/pull/3064
* Artiweb workflow fix by @jwiesler in https://github.com/KeYProject/key/pull/3098
* Fix type of `Long.MIN_VALUE` and `Long.MAX_VALUE` by @ChristianHein in https://github.com/KeYProject/key/pull/3100
* Artiweb workflow fix by @jwiesler in https://github.com/KeYProject/key/pull/3101
* Artiweb workflows by @jwiesler in https://github.com/KeYProject/key/pull/3102
* Artiweb by @jwiesler in https://github.com/KeYProject/key/pull/3103
* Removal of the Proof Collection Parser by @wadoon in https://github.com/KeYProject/key/pull/3030
* Fix comment author and nicer message by @jwiesler in https://github.com/KeYProject/key/pull/3104
* Overhaul of the Configuration by @wadoon in https://github.com/KeYProject/key/pull/3031

## What's Changed
* Fix NPE when no look and feel is configured by @FliegendeWurst in https://github.com/KeYProject/key/pull/3005
* Install SMT solvers for CI testing by @wadoon in https://github.com/KeYProject/key/pull/3001
* Fix branch name in Checkstyle script by @FliegendeWurst in https://github.com/KeYProject/key/pull/3015
* Update issue templates by @WolframPfeifer in https://github.com/KeYProject/key/pull/3004
* Fix use of unsupported string templates by @ChristianHein in https://github.com/KeYProject/key/pull/3011
* Update tests.yml by @wadoon in https://github.com/KeYProject/key/pull/3017
* Spec math mode by @jwiesler in https://github.com/KeYProject/key/pull/3014
* Fix construction of Javac issue dialog by @FliegendeWurst in https://github.com/KeYProject/key/pull/3008
* Report location on error in constant evaluation by @FliegendeWurst in https://github.com/KeYProject/key/pull/3025
* Draft: Fix javacc deprecation warning by @jwiesler in https://github.com/KeYProject/key/pull/3016
* Small tweaks to proof script engine by @mattulbrich in https://github.com/KeYProject/key/pull/3020
* Fix handling of multiline log messages by @FliegendeWurst in https://github.com/KeYProject/key/pull/3033
* Proof tree view: Multiple small changes for readability by @jwiesler in https://github.com/KeYProject/key/pull/3012
* New .git-blame-ignore-revs after history rewrite by @FliegendeWurst in https://github.com/KeYProject/key/pull/3036
* Avoid tooltip NPE for incomplete proof nodes by @FliegendeWurst in https://github.com/KeYProject/key/pull/3037
* Upload HTML test report by @wadoon in https://github.com/KeYProject/key/pull/3010
* Activate Z3 if no other SMT solver is configured by @FliegendeWurst in https://github.com/KeYProject/key/pull/3048
* Re-enable previously disabled tests by @FliegendeWurst in https://github.com/KeYProject/key/pull/3043
* Create dependabot.yml by @wadoon in https://github.com/KeYProject/key/pull/3002
* Bump org.junit.jupiter:junit-jupiter-params from 5.8.2 to 5.9.2 by @dependabot in https://github.com/KeYProject/key/pull/3051
* Bump org.junit.jupiter:junit-jupiter-engine from 5.8.2 to 5.9.2 by @dependabot in https://github.com/KeYProject/key/pull/3050
* Selection history (back + forward button) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3006
* Artiweb comment workflow by @jwiesler in https://github.com/KeYProject/key/pull/3047
* Report better error for missing model method by @FliegendeWurst in https://github.com/KeYProject/key/pull/3041
* Miscellaneous cleanups (unused classes removed etc.) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3044
* Fix #3035 by @jwiesler in https://github.com/KeYProject/key/pull/3045
* Add `merge_group` event to checks by @wadoon in https://github.com/KeYProject/key/pull/3060
* Bump org.slf4j:slf4j-api from 1.7.32 to 2.0.6 by @dependabot in https://github.com/KeYProject/key/pull/3052
* Bump com.diffplug.spotless from 6.11.0 to 6.16.0 by @dependabot in https://github.com/KeYProject/key/pull/3056
* Bump org.antlr:antlr-runtime from 3.5.2 to 3.5.3 by @dependabot in https://github.com/KeYProject/key/pull/3053
* Bump org.sonarqube from 3.3 to 4.0.0.2929 by @dependabot in https://github.com/KeYProject/key/pull/3054
* Allow user to select any installed LaF by @FliegendeWurst in https://github.com/KeYProject/key/pull/3038
* Register modifier when parsing JML spec by @FliegendeWurst in https://github.com/KeYProject/key/pull/3040
* Bump ch.qos.logback:logback-classic from 1.2.10 to 1.4.5 by @dependabot in https://github.com/KeYProject/key/pull/3055
* Formatter by @jwiesler in https://github.com/KeYProject/key/pull/3034
* Read \profile and \settings once (fixes #1738) by @FliegendeWurst in https://github.com/KeYProject/key/pull/3007
* Position information overhaul by @jwiesler in https://github.com/KeYProject/key/pull/3049
* Bump org.junit.vintage:junit-vintage-engine from 5.8.2 to 5.9.2 by @dependabot in https://github.com/KeYProject/key/pull/3069
* Bump org.antlr:antlr4 from 4.9.3 to 4.12.0 by @dependabot in https://github.com/KeYProject/key/pull/3067
* Bump org.antlr:antlr from 3.5.2 to 3.5.3 by @dependabot in https://github.com/KeYProject/key/pull/3065
* Enabling Java 17 for unit-tests by @wadoon in https://github.com/KeYProject/key/pull/3039
* Fix ProofTreeView NPE by @jwiesler in https://github.com/KeYProject/key/pull/3070
* Fix program element printing in proof saver by @FliegendeWurst in https://github.com/KeYProject/key/pull/3073
* Generic undo button for user actions by @FliegendeWurst in https://github.com/KeYProject/key/pull/3009
* Remove sonarqube from readme by @jwiesler in https://github.com/KeYProject/key/pull/3077
* Proof slicing extension by @FliegendeWurst in https://github.com/KeYProject/key/pull/3026
* Expand oss nodes by @jwiesler in https://github.com/KeYProject/key/pull/3061
* Bump org.junit.jupiter:junit-jupiter-api from 5.8.2 to 5.9.2 by @dependabot in https://github.com/KeYProject/key/pull/3082
* Bump ch.qos.logback:logback-classic from 1.4.5 to 1.4.6 by @dependabot in https://github.com/KeYProject/key/pull/3079
* Bump org.ow2.asm:asm from 4.1 to 9.4 by @dependabot in https://github.com/KeYProject/key/pull/3080
* Overflow checking by @jwiesler in https://github.com/KeYProject/key/pull/3027
* Bump org.ow2.asm:asm from 9.4 to 9.5 by @dependabot in https://github.com/KeYProject/key/pull/3089
* Bump org.slf4j:slf4j-api from 2.0.6 to 2.0.7 by @dependabot in https://github.com/KeYProject/key/pull/3088
* Logging cleanup by @jwiesler in https://github.com/KeYProject/key/pull/3093
* Fix some positions being offset by @jwiesler in https://github.com/KeYProject/key/pull/3084
* Bump com.github.johnrengelman.shadow from 7.1.0 to 8.1.1 by @dependabot in https://github.com/KeYProject/key/pull/3090
* set an import order for Java code by @wadoon in https://github.com/KeYProject/key/pull/3094
* JUnit XML files for optional-tests by @wadoon in https://github.com/KeYProject/key/pull/3096
* Update of the test oracles files of key.core.symbolic_execution by @wadoon in https://github.com/KeYProject/key/pull/3095
* Better artiweb comment workflow by @jwiesler in https://github.com/KeYProject/key/pull/3097
* Code cleanup by @jwiesler in https://github.com/KeYProject/key/pull/3064
* Artiweb workflow fix by @jwiesler in https://github.com/KeYProject/key/pull/3098
* Fix type of `Long.MIN_VALUE` and `Long.MAX_VALUE` by @ChristianHein in https://github.com/KeYProject/key/pull/3100
* Artiweb workflow fix by @jwiesler in https://github.com/KeYProject/key/pull/3101
* Artiweb workflows by @jwiesler in https://github.com/KeYProject/key/pull/3102
* Artiweb by @jwiesler in https://github.com/KeYProject/key/pull/3103
* Removal of the Proof Collection Parser by @wadoon in https://github.com/KeYProject/key/pull/3030
* Fix comment author and nicer message by @jwiesler in https://github.com/KeYProject/key/pull/3104
* Overhaul of the Configuration by @wadoon in https://github.com/KeYProject/key/pull/3031

## New Contributors
* @ChristianHein made their first contribution in https://github.com/KeYProject/key/pull/3011

**Full Changelog**: https://github.com/KeYProject/key/compare/KeY-2.10.0...nightly
