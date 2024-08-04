**Operating System Programming Interface**, Or **OsPI**

Just as how many Application Programming Interfaces (APIs) are described by having entities and operators for those entities (commonly "`CRUD`"), so does an abstract operating system and the tooling contained within it.

# Why

**The operating system is an implementation detail to the human race's desire to utilize technology to better their lives.**

POSIX suffers from lacking a framework by which it can frame its inclusion of defining some behavior and excluding others. This has historically made for a difficult update pathway and has splintered its ability to apply across operating systems, despite that being its whole raison d'être. Just see [POSIX Oriented Operating Systems](https://en.wikipedia.org/wiki/POSIX#POSIX-oriented_operating_systems).

The familiarity and behavior of various operating systems from various vendors should be converging. There has been some progress on this front in the way of Microsoft's Windows Subsystem for Linux, Apple adopting ARM for its entire hardware line, and more. But that there remains a core difference in the specification between the behavior of all of these platforms, and a commitment to adhere to legacy performance and behavior, means that there will be no way to achieve an operational singularity.

## Why Should *You* Care

If you are well-versed enough in the technological world, you are already aware of how that lack of true behavioral singularity across platforms affects your ability to do your job efficiently and effectively, and overall, how it prevents us as humans from being able to properly leverage technology to better our lives to the fullest extent.

# Backward Compatibility

**OsPI** isn't concerned in *maintaining backwards compatibility*. **It will be an initiative to drive forward operability.**

We should not be hampering our progress towards efficiency and efficacy by attempting to maintain backwards compatibility. Defining a public programming interface means needing to update that interface at times to make it "better". We need to accept that updating necessarily *always* means breaking compatibility, intentional or not.

We have constructs for pinning compatibility already and it should not be the job of an operating system specification to assure compliance and compatibility between updates to its specification. Though this may sound harsh, it is something we need to accept in order to take larger new ground in how we are able to build and use software to improve our lives.

There are already effective instances of versioning without implying some sort of compatibility between versions: Google Play Apps, Apple App Store Apps, Windows OS Builds, etc. Each of these, in effect, leverage a "version" as simply a monotonically increasing integer.

This integer defines the compatibility API. Since compatibility is a concern of the users of your programming interface, whether that be other software, or users, while it is important to express compatibility to those consumers, ultimately, the producer is not the entity that can determine if every part of a change of its specification will break the expected behavior of every consumer.

As such, the responsibility of determining compatible versions rests on the consumer. And if that consumer is a middle-entity between the producer and the end-user (i.e. a human), and that end-user relies on that specification to operate on the middle-entity consumer, it is the responsibility of the middle-entity to report that compatible version range to the user.

Fortunately, if versions are simple integers, that means reporting compatible versions is as simple as expressing integers in a list, a range, or some variation thereof. No more "semantic" constructs that need to adhere to some arbitrary definition of what "breaking" is.

# [Specification](./Specification)