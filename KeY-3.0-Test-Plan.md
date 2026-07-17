* Planned release date: 17.07.
* Feature freeze: ~~10.07.~~ **extended to end of Monday, July 13**

# Test plan

To be executed with shadowJar.

| Task | OS | Responsible | Done (revision SHA) |
|------|----|-------------|---------------------|
| Install over existing 2.12 installation | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune | 56541d |
| Fresh installation | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune | 56541d |
| Book tutorial (Chp 15) | Linux | @PiIsRational | [f7695ce](https://github.com/KeYProject/key/commit/f7695ce5993bf5c0d970c31e5d316fedced3d3f2) |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune | 56541d |
| Book tutorial (Chp 16) | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @Robert-Brune | 56541d |
| FM Tutorial | any | @Drodt |  |
| Broad Release Tests | github | @unp1 |  |
| Stress testing the UI | Linux | @Drodt,@flo2702 |  |
| " | Windows | @WolframPfeifer |  |
| " | MacOS | @unp1 |  |


# TODO

* [x] create and execute tests for records
* [x] create and execute tests for textblockliterals
* [ ] check licences
* [ ] exchange logo and update copyright date in "About KeY"

# Release steps

* Create release notes
* Create GitHub release
* Update Download page at key-project.org
* Write blog post
* KeY-all mailing list
* update version number at main branch, activate Java 21
