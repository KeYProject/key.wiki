* Planned release date: 17.07.
* Feature freeze: 10.07.

# Test plan

To be executed with shadowJar.

| Task | OS | Responsible | Done (revision SHA) |
|------|----|-------------|---------------------|
| Install over existing 2.12 installation | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune | |
| Fresh installation | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune |  |
| Book tutorials (Chps 15/16) | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune |  |
| Paycard case study + Example Chooser | any |  |  |
| Run all tests | any | @unp1 (I can do that, but shouldn't the CI take care of this?) |  |
| Stress testing the UI | Linux |  |  |
| " | Windows |  |  |
| " | MacOS | @unp1 |  |


# TODO

* [ ] create and execute tests for records
* [ ] create and execute tests for textblockliterals
* [ ] check licences
* [ ] exchange logo and update copyright date in "About KeY"
* From KeY 2.12 test plan: The paycard case study fails (?)
  * `result_getCause = self.getCause()@java.lang.Throwable;` cannot be executed symbolically. (getCause PO)
  * similar for getMessage
  * `LogFile.getMaximumRecord` does not close automatically
  * This is the same behaviour as 2.10, hence no regression.
  * paycard study will be superseded by new tutorial anyway

# Release steps

* Create release notes
* Create GitHub release
* Update Download page at key-project.org
* Write blog post
* KeY-all mailing list
* update version number at main branch, activate Java 21
