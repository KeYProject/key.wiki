* Planned release date: ~~17.07.~~ **extended to end of Wednesday, July 22**
* Feature freeze: ~~10.07.~~ **extended to end of Monday, July 13**

# Test plan

To be executed with shadowJar.

| Task | OS | Responsible | Done (revision SHA) |
|------|----|-------------|---------------------|
| Install over existing 2.12 installation | Linux | @PiIsRational | [f7695ce](https://github.com/KeYProject/key/commit/f7695ce5993bf5c0d970c31e5d316fedced3d3f2) |
| " | Windows | @WolframPfeifer | [4f04a40](4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | MacOS | @Robert-Brune | [56541d4](https://github.com/KeYProject/key/commit/56541d4aa22207940e2eea72b0e98257ced99a26) |
| Fresh installation | Linux | @PiIsRational | [f7695ce](https://github.com/KeYProject/key/commit/f7695ce5993bf5c0d970c31e5d316fedced3d3f2) |
| " | Windows | @WolframPfeifer | [4f04a40](4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | MacOS | @Robert-Brune | [56541d4](https://github.com/KeYProject/key/commit/56541d4aa22207940e2eea72b0e98257ced99a26) |
| Book tutorial (Chp 15) | Linux | @PiIsRational | [f7695ce](https://github.com/KeYProject/key/commit/f7695ce5993bf5c0d970c31e5d316fedced3d3f2) |
| " | Windows | @WolframPfeifer | [4f04a40](4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | MacOS | @Robert-Brune | [56541d4](https://github.com/KeYProject/key/commit/56541d4aa22207940e2eea72b0e98257ced99a26) |
| Book tutorial (Chp 16) | Linux | @PiIsRational |  |
| " | Windows | @WolframPfeifer | [4f04a40](4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | MacOS | @Robert-Brune | [56541d4](https://github.com/KeYProject/key/commit/56541d4aa22207940e2eea72b0e98257ced99a26) |
| FM Tutorial | any | @Drodt | [4f04a40](https://github.com/KeYProject/key/pull/3925/changes/4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| Broad Release Tests | github | @unp1 |  |
| Stress testing the UI | Linux | @Drodt,@flo2702 | @Drodt: [4f04a40](https://github.com/KeYProject/key/pull/3925/changes/4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | Windows | @WolframPfeifer | [4f04a40](4f04a40c65fabbf14855b269af3c3f5d79a69776) |
| " | MacOS | @unp1 | f7695ce, 459732f, 56541d4 |


# TODO

* [x] create and execute tests for records
* [x] create and execute tests for textblockliterals
* [x] check/regenerate licences for external libraries (AW)
* [x] exchange logo and update copyright date in "About KeY" (WP)

# Release steps

* [ ] Create release notes (AW)
* [ ] Create GitHub release (AW 3.0)
* [ ] Create GitHub release (RB 2.12.4)
* [ ] Update Download page at key-project.org (WP)
* [ ] Write blog post (WP)
* [ ] KeY-all mailing list (AW)
* [x] update version number at main branch
